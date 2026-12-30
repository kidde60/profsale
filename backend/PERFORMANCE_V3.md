# Profsale performance release 3 (backend 0.15.0 / frontend 0.14.0)

## Upgrade together
1. Complete and reconcile active tills and offline queues before maintenance. Back up the PostgreSQL database and verify the backup; preserve the existing DATABASE_URL, SECRET_KEY and deployment configuration.
2. Stop API writes and workers, install backend requirements in the existing virtual environment and run `alembic upgrade head`. Revision f7a241dc8921 creates shared anonymous API timing buckets and tenant/name paging indexes. It does not alter sales, stock, credit or authentication data.
3. Start the API, notification and report-export workers, deploy the rebuilt frontend dist/ together, and close/reopen installed PWAs while online to load the new static shell.
4. Verify /api/v1/health, /docs, login, branch selection, inventory, customer search, a disposable test sale, email queue, exports and offline authorization. Do not test by posting fake sales into a real business. Check the backup and restore process separately.

## Connected pages
- `GET /api/v1/workspace/inventory?branch_id=...&search=...&offset=0`: up to 48 products (including inactive), matching branch balances, categories, recent movements and whole-catalogue/branch summary. Set context=false for subsequent searches/pages and omit branch_id for catalogue-only browsing. Optional tracked_only/barcode_only filters serve movement and label selection. Permission checks and tenant isolation still apply.
- `GET /api/v1/workspace/customers?branch_id=...&search=...&offset=0`: up to 48 customer accounts with exact branch totals, search by name, phone or email. Optional active_only=true and retain=<customer UUID> keep the selected customer available between pages while preserving scope. context=false skips aggregates. Retained customer is outside the page count if necessary.
- `GET /api/v1/workspace/pos?...&paged=true&customer_paged=true&customer_retain=...`: first POS page contains 48 products and 48 customers (plus existing cart metadata and retained customer when applicable). Older clients can still use existing list APIs. Product and customer search is debounced and cancels stale reads.
- Stock movement selection is server-searchable and retrieves units and lots for the chosen product; barcode labels use searchable product selectors.
- Advanced stock, purchasing and other complex management modules may still need larger lists. SQL case-insensitive substring search is bounded in response size but is not a full-text search engine. Profile actual tenant data before adding specialized indexes or changing pagination.

## Offline local browsing
The encrypted IndexedDB grant now permits up to 5,000 eligible products and 5,000 approved credit accounts by default. These settings may be adjusted up to 10,000 each, subject to the serialized snapshot cap (default 8 MiB, max 16 MiB). If a limit is exceeded, issuance is rejected explicitly; nothing is silently omitted. Only eligible product balances/units are loaded. Existing product eligibility, batch/expiry exclusions, credit permissions, quotas, cash/credit validation, expiry, reconciliation and conflict rules are unchanged.
The till browses 100 products per page and 48 approved customers at a time with local search. Barcode scan searches the entire authorized snapshot. Offline customer search uses the downloaded name; online search also uses phone/email. Newly created products and changed data require a fresh authorization after safely closing/reconciling the current grant. Test device memory, encryption latency, persistent storage and authorization download on target low-end phones.

## Multi-worker monitoring
The root/authorized platform monitoring page now shows a rolling 15 UTC-minute window of matched API-route counters across API processes sharing one database (including restarted/exited workers' recent timings). Local observations are accumulated in memory and flushed approximately every 10 seconds through a dedicated background thread; a process crash can lose unflushed counts. Older buckets are removed after 60 minutes. Reports merge absolute counters without counting the same worker bucket twice; p95 is an approximate histogram upper bound, not an exact percentile. Worker visibility is based on recent flushes (within three configured intervals). No tenant identifiers, raw paths, searches, payment data, tokens or request bodies are collected. Monitoring storage is part of the regular database; no Redis is necessary at this stage. A flush failure logs a warning and does not block checkout.

## VPS validation still required
Use the existing Nginx template (ops/performance/nginx-ledgerpoint.conf), HTTPS, explicit CORS origins and no-store private API responses. Set appropriate PostgreSQL connection/worker limits for your actual VPS. The template is not an installed or verified production proxy. Test on the chosen VPS with representative inventory and concurrent cashiers, verify mobile latency and backups, and tune using measured data. See PERFORMANCE_V2.md for prior load-test procedures and baseline evidence.

After the HTTPS reverse proxy and dist/config.js are configured (API_BASE: '/api/v1'), run the non-mutating deployment smoke check from a client machine:
```bash
python ops/performance/check_deployment.py https://YOUR-POS-DOMAIN
```
Use --skip-docs if documentation is deliberately access-restricted. The script checks the current API/PWA, no-store, server timing, gzip and service worker revalidation; it does not validate authenticated sales, worker health or actual capacity. For production Uvicorn use --no-access-log if request paths/search terms must not appear in process logs; the example Nginx configuration already disables API access logging.

## Verification of this release
- PostgreSQL 16.11: 67 regression tests passed. Alembic reported no new upgrade operations after applying the migration.
- Disposable SQLite development mode: 66 tests passed and the PostgreSQL-only concurrency test was skipped.
- Frontend: 20 Node tests passed; static build and JavaScript syntax checks succeeded.
- Browser integration at phone widths (360 and 390 px) and desktop: mobile scan, partial-credit checkout (70,000 total / 50,000 paid / 20,000 outstanding), receipt and checkout recovery passed. A separate mobile run verified 48-item catalogue pages, continuation, retained cart metadata, remote customer search and retained customer, inventory paging, stock-movement and label pickers, customer management search, CSV export download, offline product page navigation, local customer selection and offline barcode lookup.
- Two actual Uvicorn API processes using disposable PostgreSQL persisted timing histograms; the saved aggregate of 227 requests matched the combined snapshot of 227. This is a functional aggregation check, not a VPS speed benchmark.
- No production VPS, public HTTPS proxy, live SMTP delivery, offsite backup or real-device low-memory capacity test was performed in this release.
