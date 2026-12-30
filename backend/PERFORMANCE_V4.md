# Profsale v0.17.0 — Performance and mobile navigation

## Update
Deploy backend v0.17.0 and all frontend dist/ files v0.17.0. Preserve the existing production database, SECRET_KEY, SMTP settings, API_BASE and same frontend origin. No new Alembic revision is required; verify the database is already at the existing migration head and take the normal pre-deployment backup. Restart API workers and reopen installed PWAs online. The service worker advances to v18; do not delete site data or IndexedDB if offline transactions remain.

## Actual backend changes
- GET /api/v1/workspace/overview accepts optional compact=true (default false, preserving the full previous response). The compact period has only the dashboard's totals, collection methods, top products and period metadata. The notice, recent-sale and low-stock permission checks remain unchanged. Full sales reports continue calculating their complete historical receivables, payables and other summaries.
- Dashboard and full reports use the same sales, collections, cost, expense, return and profit expressions. Independent expense/return sums are fetched in a single SQL round trip, with Decimal subtraction in Python. The compact branch does not compute unused historical debt/payable reports.
- User/session lookup and membership/tenant lookup each use one joined query rather than two sequential database calls. Revocation, expiration, password/email gates, membership activity, tenant activity, role permission checks and branch restrictions remain active. No authorization result is cached.
- Browser-facing CORS exposes Server-Timing to configured origins. The response timing includes server middleware/dependency/handler processing; client duration includes additional network and response work.

## Safe perceived speed
Recently visited selected management screens may display a bounded inert, read-only session-memory preview while the server revalidates. There is no persistent private API caching and no preview checkout. All fresh writes, payment validation, stock and credit checks still require the server. Explicit refresh and changes to filter/branch continue using fresh data. The separately encrypted offline grant and queue remain unchanged.

If the observed page load is near 5 seconds, reproduce it, then open More → Connection & speed (or Account on desktop). Note:
1. Page ready elapsed time
2. API request count
3. Slowest browser request time
4. Server processing of that request
5. Whether the first load, every navigation or only a particular screen is slow.

A large browser/server gap suggests investigate network, DNS/TLS, reverse proxy, queueing, CORS or response transfer. High server duration suggests inspect database latency/queries and the Platform → System monitoring page. Check the VPS and database placement, CPU/RAM/connection pool, proxy and representative data. Use the existing same-origin HTTPS Nginx template and relative API_BASE='/api/v1' in production when API and frontend share a domain. These are diagnostic directions, not a confirmed explanation of a remote 5-second observation.

## Verification
- SQLite disposable database: 67 backend tests passed, one PostgreSQL-only concurrency test skipped. Compact dashboard compared with full report on a nonzero closed-period sale (UGX 70,000, UGX 50,000 collected) and identical current summary, recent sales and inventory alerts. Measured full request: 32 SQL statements; compact: 15, including access checks (about 53% fewer statements). This is a query-count comparison, not a measured remote latency reduction.
- 23 frontend unit tests passed.
- Browser integration: owner 21 pages, restricted report staff 3 pages, root 9 pages identical to desktop at six phone/tablet sizes. Search and final menu action reachable; user footer stays pinned. With artificial 5s delay on the inventory endpoint, a repeat-visit read-only preview appeared in 43–53 ms locally, and fresh data in ~5.1s. The preview did not permit stale actions.
- Existing mobile scan, partial payment, receipt/recovery, sidebar scrolling, offline cached app, long-cart checkout, disconnected SKU search and provisional partial-credit receipt passed.
- The actual user's network/hosting environment, physical Android/iOS and PostgreSQL deployment were not benchmarked or retested in this release. A cold first visit still requires the server; no guaranteed 1-second load claim.

