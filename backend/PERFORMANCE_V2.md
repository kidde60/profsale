# Profsale scalability and asynchronous reports

**Backend 0.14.0 / frontend 0.13.0.** Update both components. The existing endpoints are retained, but the updated frontend relies on new routes and the new database migration.

## Upgrade safely

1. Synchronize any pending offline sales and saved checkouts; do not clear browser storage while unposted offline transactions exist.
2. Back up PostgreSQL and verify that the backup can be restored. Retain DATABASE_URL, SECRET_KEY, SMTP, backup settings and existing tenant data.
3. Stop API writes and both workers. Install the updated backend dependencies in the existing Python environment, run `alembic upgrade head`, and restart the API and notification worker. New revision **e6bb740256c1** adds report_exports and indexes for online catalogue/history queries. It is forward-only; use a verified backup for rollback.
4. Start the **separate** export worker from pos_backend: `python -m app.export_worker`. It uses the same database and config, not SMTP. For VPS startup, adapt ops/performance/ledgerpoint-export.service to the actual application user and paths; install with systemctl, daemon-reload and enable --now. One export worker is recommended on a small VPS. The notification worker remains independent.
5. Build the frontend with `npm run build`. Close old app tabs and installed PWA windows, then reopen to activate the new service worker. Do not clear offline data.
6. Check /api/v1/health, /docs, online checkout, offline till and Platform → System monitoring.

## Hybrid product search

The connected POS loads up to **48 active product cards** at a time, along with stock availability and units only for those products. Additional results are requested through Load more. Search is executed on the server, with a 250 ms debounce and abortable, scoped reads. Barcode and exact SKU resolution use the whole authorized catalogue independently of current search/category/page. Items already in the cart retain pricing, stock and unit metadata during search; checkout still validates live price, stock and credit server-side. The existing inventory management screen and customer dropdown may load larger lists; those management/form workflows are not converted to fully paged searches in this release.

The authorized offline till independently downloads its encrypted snapshot; it does not use online catalogue search. It searches all eligible downloaded products locally by name, SKU and barcode, displaying up to 100 matching entries. The existing 2,000-product snapshot limit, batch-item restrictions, quotas, grants and provisional receipt rules remain in place. Products added after the snapshot require a newly authorized snapshot.

| New/updated API (under /api/v1) | Contract |
| --- | --- |
| GET /workspace/pos?branch_id=…&paged=true | Paged bootstrap, optional search, category_id and comma-separated retain IDs (up to 100 cart products). catalogue_ids identifies displayed items, catalogue_more indicates additional results; products/stock/units may include retained cart items. Other POS context remains included. Legacy requests without paged=true retain v0.13 behavior. |
| GET /workspace/catalogue?branch_id=…&search=…&category_id=…&offset=48 | Bounded sale catalogue of 48 results; returns products, units, stock, catalogue_ids and catalogue_more. Search string at most 100 characters. |
| GET /workspace/catalogue?branch_id=…&code=… | Exact barcode first, then exact SKU, then unique case-insensitive SKU. An ambiguous SKU returns 409. Branch and permission checks apply; no cross-tenant records. |

## Background CSV exports

Reports, Sales history and Inventory have **CSV exports** controls. A user requests a new export, continues work, and opens the dialog to refresh its status/download. CSV exports use durable queue records with PostgreSQL row locks and bounded retry leases; data generation occurs in a separate worker, not on an HTTP request.

- Sales history: inclusive tenant-local date range up to 366 days, current payment/outstanding/return status for those receipts at generation time. Includes receipt number and UTC creation date, not customer names/phones.
- Inventory: catalogue and selected branch stock as of generation, physical versus available quantities excluding expired lots. No cost column.
- Completed sales period: daily/weekly/monthly sales-report metrics anchored to the request timestamp; collections and top products in a metric-value CSV.
- Files are limited to 50,000 data rows or 8 MiB. At most 3 active and 10 unexpired jobs per tenant. All job listings, status and downloads are restricted to the requesting actor, current tenant, branch and feature permissions. Authorization is checked again at generation, completion and download. CSV cells that could execute spreadsheet formulas are neutralized.
- Files and job records expire 24 hours from request and are purged by the worker. Existing encrypted database backup retention can retain historical export data until backup expiry.
- Generation uses a consistent PostgreSQL read transaction and 120-second statement timeout; expired worker leases may retry up to three claims. A job that exceeds its size/row limit fails explicitly rather than silently truncating.

| API | Behavior |
| --- | --- |
| POST /exports | Enqueue. Requires operation_id, branch_id, kind (sales_history, inventory or sales_period), plus start/end for history or period for completed report. HTTP 202, idempotent by actor and operation ID. |
| GET /exports?branch_id=… | List own unexpired exports accessible in one branch. |
| GET /exports/{id} | Status: queued, processing, completed or failed; expiry, error, rows and bytes. |
| GET /exports/{id}/download | Private CSV, only if completed and still authorized. |

## Monitoring and deployment

- Platform → System monitoring shows restricted API route-level request count, average, recent p95, slow count, errors, export queue, and export worker heartbeat. Counters are bounded **per API process** (not cluster-wide) and reset on restart. No request bodies, query terms, bearer tokens or tenant IDs in the custom performance metrics or slow-request log. Logs use matched route templates; default separate server access logs may include URLs and should be disabled for sensitive deployment if not needed.
- Set SLOW_REQUEST_MS=800 (configurable), EXPORT_POLL_SECONDS=10. Monitor API and export worker via systemd journal.
- The included **ops/performance/nginx-ledgerpoint.conf** is a template, not a live deployment: replace example hostname, certificate paths, and static root, obtain valid TLS certificate, set frontend dist/config.js API_BASE to '/api/v1', bind Uvicorn on loopback, run nginx -t before reload, and ensure no public caching of authenticated data. Gzip appropriate text/JSON/CSV responses, not token/login responses. Authenticated requests remain non-cacheable. Verify response compression with the client's Network panel. Avoid 'immutable' caching for non-content-hashed frontend assets.
- PostgreSQL connections are explicitly UTC to keep transaction replay serialization stable on servers configured to different local timezones. User-facing reports still use the tenant's configured timezone.

## Reproducible load validation

Use an isolated PostgreSQL database and disposable API with registration enabled. The test creates tenants, users, products, tills, customers and actual financial transactions; never point it at production. The target is local by default; an HTTPS staging URL requires an explicit switch.

```bash
python ops/performance/load_test.py --confirm-disposable --tenants 2 --cashiers 2 --products 75 --sales 10
```

The harness checks stock, customer credit, tenant isolation and exact idempotent replay while multiple cashiers submit and search concurrently. It reports request counts, mean, p95/max latency and sales throughput; it does not hide errors in timing averages. A test run on local PostgreSQL 16.11 (same disposable machine, 2 tenants, 4 simultaneous cashiers, 75 products each) posted 40 sales with zero reconciliation errors. Observed p95: POS initial 126.3 ms, exact lookup 63.7 ms, partial-credit sale 214.1 ms. These are local smoke/load-test results, not projected VPS capacity or an SLA. Test larger representative catalogues, users, branches and mobile networks on the VPS before launch.

Backend: all 64 tests passed against PostgreSQL 16.11, including row-lock concurrency. SQLite development: 63 passed, one PostgreSQL-only test skipped. Frontend: 19 unit tests passed, static build succeeded. Browser tests mobile-browser.cjs and scalable-pos-browser.cjs passed on disposable local services: mobile checkout and recovery, paged search and retained cart products, background CSV download and offline catalogue/barcode search with zero API requests while disconnected.

For subsequent performance work use the earlier PERFORMANCE.md for the baseline request counts. Large period overview aggregation, inventory management search and customer selection remain potential tuning areas, depending on production profiling.
