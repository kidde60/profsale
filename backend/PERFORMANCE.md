# Workspace performance release

Backend 0.13.0 / frontend 0.12.0. Both components must be deployed together. This change does not add a database table or Alembic revision. Back up an existing database before upgrading, run `alembic upgrade head` to ensure any earlier migrations are applied, and retain the existing database URL and secret.

## New read endpoints

The existing endpoints remain supported. Interactive API documentation is at `/docs` (OpenAPI JSON is included).

| Method and route (under /api/v1) | Purpose |
| --- | --- |
| GET /workspace/bootstrap | Business settings and branches accessible to the authenticated membership. |
| GET /workspace/overview?branch_id=…&period=daily | Exact completed-period sales report, current outstanding balance, at most five recent sales, six low-stock alerts and five current owner announcements. |
| GET /workspace/pos?branch_id=… | First 200 records each of authorized products, stock, product units and customers; categories, own open shift and prepared checkout recovery. The frontend requests further pages only when a collection reaches the chunk size. |

Use the bearer token and `X-Tenant-ID` as with the existing API. Branch access and each underlying read permission are checked. The overview requires reports.view; POS requires sales.create. Sales-history GET /sales accepts optional search (receipt number, payment status or date), plus limit and offset.

## Request reductions

Observed GET counts from the old and new releases in a local Chromium browser against the same disposable API and empty business for one active owner and a small/empty business, not counting login POST, token refresh, preflight or individual product media:

| Page | Before | After |
| --- | ---: | ---: |
| Sign-in to overview (includes identity and bootstrap) | 9 | 3 |
| Overview (after sign-in) | 6 | 1 |
| Point of sale | 8 | 1 |
| Inventory | 6 | 4 |
| Sales history | 3 | 1 |
| Reports | 4 | 2 |
| Customers | 2 | 1 |
| Suppliers | 3 | 1 |

Larger catalogues can require additional continuation requests. Counts are not a guarantee of elapsed performance on a deployed VPS. Sales and notification-delivery histories request 51 rows at a time and display 50, with Previous/Next; catalogues initially render 48 entries with a Show more control. Product units, stock lots, registers, roles and other form-specific data are fetched when needed. Navigation cancels replaced reads and ignores stale responses. Stock listing computes lot quantities in a grouped query rather than a query per product.

## Deployment and security

- Keep PostgreSQL on a persistent service. Do not use SQLite for production. When evaluating page times, check the Network panel with a small and representative populated business; compare API server duration, response bytes and request counts.
- Prefer one HTTPS origin: serve the frontend's built dist/ folder and reverse-proxy /api/v1/ to the API. Set API_BASE to '/api/v1' in deployed dist/config.js. This avoids cross-origin preflights. If separate domains are needed, set CORS_ORIGINS exactly to the frontend origin; the API allows a one-hour preflight lifetime.
- Enable response compression at the reverse proxy for appropriate JSON/text assets and configure static caching/revalidation. Keep service-worker.js/sw.js, index.html and config.js promptly revalidated; do not publicly cache authenticated API responses. Static PWA assets are cached by the service worker; session tokens and financial responses are not.
- Restart application processes after deployment and rebuild the PWA with npm run build. Close old installed PWA windows/tabs and reopen so its updated service worker can activate. Do not clear site data if unsynchronized offline transactions exist.
- Check real POS checkout and pending checkout recovery, customer payments, stock receiving and the notification worker after upgrading. Test with mobile data and a representative catalogue before production rollout.

## Validation

Release checks: 59 backend tests passed and one PostgreSQL-only test skipped; 17 frontend unit tests passed; static build succeeded. Local Chromium verified the request-count comparison, rapid navigation, zero horizontal overflow at 360px/390px/1280px, partial-credit sale and checkout recovery. Run backend pytest, frontend npm test and npm run build. The optional performance-browser.cjs verifies the GET counts for an empty business; set POS_BASELINE_URL to compare with an independently served previous frontend. The optional mobile-browser.cjs Playwright test exercises barcode/manual entry, split cash/credit checkout, responsive widths and recovered checkout. Browser smoke testing requires an installed Chromium executable, a disposable local API and frontend.
