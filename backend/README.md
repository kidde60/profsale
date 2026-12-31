# Profsale POS & Inventory Management System – Backend v0.19.0

**Current release:** Compact dashboard queries, fewer authentication/tenant lookup round trips, and exposed server timing for browser diagnostics. See [PERFORMANCE_V4.md](PERFORMANCE_V4.md) for migration-free upgrade notes and test results. Profsale branding and offline compatibility are retained.

Latest release: bounded inventory and customer search/pagination, expanded locally searchable offline grants, and shared worker timing. See backend PERFORMANCE_V3.md for upgrade instructions.

## Workspace performance
The dashboard and till use consolidated permission-scoped read endpoints; histories are paginated and form-only lookups deferred. Update frontend to v0.15.0. Paged server-side POS search, durable background CSV reports, monitoring, Nginx and load-testing tools are included. See [PERFORMANCE_V2.md](PERFORMANCE_V2.md) for migration and worker startup; [PERFORMANCE.md](PERFORMANCE.md) records the earlier baseline.

Development release for the multi-tenant POS architecture in the Version 2.0 requirements document.

## What is implemented

- User-level account email verification, verified-email password recovery, protected-root console recovery, hashed rate limits, encrypted transactional email queue, and online session/device review and revocation. Read [ACCOUNT_SECURITY.md](ACCOUNT_SECURITY.md) before upgrading.

- Durable, idempotent online checkout preparation, recovery, cancellation and replay with mobile-focused POS. See [MOBILE_CHECKOUT.md](MOBILE_CHECKOUT.md).

- Super Admin dashboard, tenant/subscription directory, billing reports, restricted platform roles, tenant support desk with private screenshots, notices, opt-in expiry/support emails, platform audit and worker health. See [SUPER_ADMIN.md](SUPER_ADMIN.md).

- Double-entry accounting with owner-reviewed opening cutover, transaction-linked journals, chart of accounts, manual journals/reversals, period locking, trial balance, general ledger, P&L, balance sheet, cash flow and control-account reconciliation. Read [ACCOUNTING.md](ACCOUNTING.md).

- Root-managed subscription plans, manually recorded prepaid terms, branch/staff quotas, owner subscription history and consent-verified customer credit reminders. See [SUBSCRIPTIONS_AND_REMINDERS.md](SUBSCRIPTIONS_AND_REMINDERS.md).

- Product photos, private thumbnails, manufacturer and generated store barcodes, printable label PDFs and original receipt PDFs. See [PRINTING.md](PRINTING.md).

- Authorized offline till: immutable catalogue/credit/stock snapshots, bounded grant quotas, encrypted durable browser queue, idempotent synchronization and auditable conflict review. See [OFFLINE_POS.md](OFFLINE_POS.md) for upgrade, API and limitations.

- Advanced inventory: lot/expiry and FEFO checkout, package conversions, wholesale prices, approved counts, dispatch/partial receipt branch transfers, quarantine/disposal, stock valuation and atomic Excel/CSV import. Read [ADVANCED_INVENTORY.md](ADVANCED_INVENTORY.md) for the v0.4 upgrade and operational rules.

- Python FastAPI REST API, SQLAlchemy 2.x and Alembic, with PostgreSQL as the intended database. SQLite is supported for disposable development tests only.
- Registration of a business, automatic creation of a main branch, till, business owner and role templates. Protected root administrator bootstrapped by an authorized console command. Root can create or suspend platform staff and manage tenant activation.
- JWT login, rotating hashed refresh tokens, Argon2 password hashing, sign-out and forced first-login password change for staff created by administrators.
- Business owner staff creation, role assignment, custom permission roles, staff suspension and optional single-branch scope. Owner privileges cannot be assigned to ordinary staff.
- Products, categories, SKU/barcode search, price/tax settings, opening stock, receiving/adjusting stock, movement history and weighted-average cost.
- Cash registers and cashier shifts, cash movements, closing reconciliation and discrepancy approval.
- Customer profiles, configurable credit terms and credit limits, full cash sales, mixed tender, full credit and partial payments, stock deductions, payment records, receipt data and debt repayment allocations.
- Customer balances and statements, receivables, receivables aging, simple all-time sales/cash/estimated profit summary and tenant-wide audit log.
- Idempotency keys for sales, repayments and stock/cash movements. Repeated identical operations by the same actor return the original result. A reused key with a changed operation is rejected. PostgreSQL tenant-row locking serializes mutations in this development architecture.

- Owner email verification and opt-in preferences, queued low-stock alerts and internal restock order lifecycle updates.
- Scheduled daily, weekly and monthly sales summaries, period report API, background SMTP worker, delivery retries and owner-only delivery history.

- Supplier profiles, multi-line purchase orders, controlled receipt/invoice creation, payable statements, partial supplier payments and purchase returns.
- Operating expenses and separately linked reversals, with cash drawer movements for actual cash payments/receipts.
- Customer sale returns, credit-first debt adjustments, refunds against original allocated payments and stock-condition handling. Period reports and email summaries now include returns, expenses and supplier payables.

See [FINANCE.md](FINANCE.md) for the v0.3 upgrade procedure, permission design, full example workflows and API contracts.

This is a runnable **development release**, not the complete commercial SaaS system. No production data or deployment has been created.

## Architecture

```text
pos_backend/
  app/
    api/                API routers
    services/           Checkout, payment/ledger and shared posting services
    config.py           Environment-driven settings
    db.py               Engine and session lifecycle
    deps.py             Authentication, tenant context and permission enforcement
    models.py           68 relational tables
    schemas.py          Validated request models
    security.py         Password hashing and token issuance
    permissions.py      Atomic permissions and role templates
    bootstrap.py        Protected root initialization CLI
    main.py             FastAPI app
    notification_worker.py Separate recurring email scheduler and delivery process
    notification_schemas.py Typed notification, sales-report and restock schemas
  alembic/              Versioned schema migrations
  schema.postgresql.sql PostgreSQL DDL (generated from Alembic; optional reference)
  tests/                Functional API and concurrency tests
  examples/             Local demo script
  compose.yaml          Local PostgreSQL container
  Dockerfile            Containerized API
  .env.example          Environment template (no live secrets)
```

Tenant access requires a bearer token and an explicit validated X-Tenant-ID header. Scoped resource queries and composite foreign keys enforce tenant ownership. Branch-specific users are limited to their assigned branch; catalogue viewing is business-wide, catalogue mutation requires all-branch access. For this phase a customer is assigned to one branch, and each staff membership has one role. All-branch roles can access all permitted branches.

## VPS backup and recovery
See [VPS_BACKUPS.md](VPS_BACKUPS.md) for the encrypted PostgreSQL backup agent, six-hour systemd timer, independent storage, monitoring and non-destructive recovery utility. No new database migration is required. MFA enrollment remains deferred; it is not mandatory.

## 1. Local setup (Mac / Linux)

Install Python 3.12 and have PostgreSQL available. Docker Desktop is optional if you already have PostgreSQL.

Open Terminal inside the extracted pos_backend folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements-dev.txt
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Replace SECRET_KEY in .env with the generated value. Do not commit or share .env. If using local PostgreSQL via the included Docker Compose service, .env.example provides matching development-only database credentials:

```bash
docker compose up -d db
docker compose ps
alembic upgrade head
uvicorn app.main:app --reload
```

Wait until PostgreSQL is healthy before running the migration. If using an existing Postgres server, create an empty database and set DATABASE_URL in .env to its own connection string instead of starting Compose. The schema SQL file is a reference export; do **not** run both that SQL and Alembic against the same empty database.

Open:

- API docs and interactive testing: http://127.0.0.1:8000/docs
- OpenAPI JSON: http://127.0.0.1:8000/openapi.json
- Health check: http://127.0.0.1:8000/api/v1/health

If port 5432 is already used by another Postgres instance, use that database or change the compose port and DATABASE_URL together. On Windows use the matching PowerShell activation command.

### Alternative disposable local test database

You can temporarily set DATABASE_URL=sqlite:///./local-test.db in your .env, run Alembic and start the API. This mode lacks PostgreSQL concurrency guarantees and is not suitable for deployment or real financial records.

## 2. Bootstrap the platform root

After migration, run:

```bash
python -m app.bootstrap --email YOUR_CONFIRMED_POS_ROOT_EMAIL
```

The command prompts for a temporary password securely, refuses to elevate an existing ordinary account and refuses to replace an existing root. The root email is deliberately configurable; the e-learning root email is not automatically granted POS access. Use a password of at least 12 characters. Log in, call POST /api/v1/auth/change-password, log in again, then use platform endpoints. This command is for an authorized local/deployment console only.

## 3. Try the API

The sample script creates a new demo business, adds opening stock, opens a till, creates/enables a customer credit account, sells UGX 70,000 of goods with UGX 50,000 cash received, then collects UGX 20,000 in installments. It is designed for a local development server only, not a production database.

```bash
python examples/demo.py
```

Or manually test from Swagger using the following sequence (all paths prefixed with /api/v1).

1. POST /tenants/register with name, business_type, full_name, email, password, currency and timezone. Response includes tenant_id, branch_id and access_token.
2. Click Authorize in Swagger and enter access_token. Supply returned tenant_id as the X-Tenant-ID header on each tenant request.
3. POST /products with a unique SKU, name and price (e.g. "70000"). POST /stock/movements with operation_id (random UUID), branch_id, product_id, quantity, kind "opening", unit_cost and reason.
4. GET /registers?branch_id=... and POST /shifts/open with the register ID and opening amount.
5. POST /customers with branch_id, name and phone. PATCH /customers/{id}/credit-account with enabled=true, credit_limit and credit_days. Newly created credit accounts are disabled by default; only credit.manage permission grants credit.
6. POST /sales using an operation UUID, shift_id, customer_id, lines and tenders. Use the receipt ID to check the sale.

```json
{
  "operation_id": "REPLACE_WITH_UUID",
  "shift_id": "REPLACE_WITH_SHIFT_UUID",
  "customer_id": "REPLACE_WITH_CUSTOMER_UUID",
  "lines": [{"product_id": "REPLACE_WITH_PRODUCT_UUID", "quantity": "1"}],
  "tenders": [{"method": "cash", "amount": "50000"}]
}
```

For a product priced UGX 70,000, the response contains total "70000.00", paid "50000.00", outstanding "20000.00", status "completed", payment_status "partially_paid". The server calculates totals using catalogue prices. There are no browser-entered sale totals.

7. POST /customers/{id}/payments with a **new** operation_id, same open shift, and tender {"method":"cash","amount":"10000"}. Repeat with another new UUID to settle the balance. Optional sale_id allocates to a specified invoice; otherwise oldest due first.
8. GET /customers/{id}/statement, /sales/{id}, /sales/{id}/receipt, /stock?branch_id=..., /receivables?branch_id=..., /reports/summary?branch_id=..., /shifts/{id}.
9. POST /shifts/{id}/close with actual_closing. A difference requires manager-authorized close and reason.

Use amounts as decimal strings. Cash tender may exceed the remaining sale amount and change is calculated; other tenders may not overpay. Noncash manual entries are recorded as accepted by the cashier but clearly marked manual_unverified: they are **not** electronic provider confirmation.

## 4. Staff management

Owner: GET /roles, GET /permissions, POST /roles for custom roles, PUT /roles/{id} to edit a role, POST /staff with role_id, optional branch_id and temporary_password. Staff log in using the given temporary password, call the change-password endpoint, then sign in again. PATCH /staff/{membership_id} changes branch, role or active status. Branch-scoped staff cannot manage all-branch roles or see another branch's stock, customers, registers or sales.

Platform root: GET /platform/tenants, PATCH /platform/tenants/{id}, GET/POST /platform/staff, PATCH /platform/staff/{id}. The root is protected and has no routine tenant-data browsing access.

## 5. Email notifications and restock orders

### Upgrade an existing v0.1.0 installation

Back up your database first. Keep the existing database connection, SECRET_KEY and other configuration; do not initialize a replacement database. Extract the updated source and run:

```bash
pip install -r requirements.txt
alembic upgrade head
```

The v0.2 migration adds notification_preferences, email_outbox, low_stock_states and restock_orders without intentionally dropping existing data. The original migration is retained. The v0.3 finance migration also runs when upgrading to the latest head; see FINANCE.md. Restart the API with the new code.

### SMTP and scheduling

In the existing .env (or the deployment environment), set the following using a real sender account or transactional email provider:

```dotenv
SMTP_HOST=YOUR_PROVIDER_SMTP_HOST
SMTP_PORT=587
SMTP_SECURITY=starttls
SMTP_USERNAME=YOUR_SMTP_USERNAME
SMTP_PASSWORD=YOUR_SMTP_PASSWORD
SMTP_FROM_EMAIL=YOUR_AUTHORIZED_SENDER_ADDRESS
NOTIFICATION_POLL_SECONDS=60
EMAIL_MAX_ATTEMPTS=5
```

For implicit TLS select SMTP_SECURITY=ssl and the provider's corresponding port. Do not put SMTP credentials in the frontend or source control. With no SMTP configuration the worker can queue jobs but will not deliver email, and requesting email verification returns 503.

Run the API as usual, and in a **second terminal/process** (same environment and database):

```bash
python -m app.notification_worker
```

Run one cycle with `python -m app.notification_worker --once`. In production, deploy the worker as a supervised always-on background service alongside the API. The worker must be running to send alerts or reports. The API does not wait for SMTP during checkout. A pending message is retried with bounded exponential delay, and its delivery status can be checked in the owner dashboard. Period keys prevent duplicate report queue entries; SMTP delivery is at-least-once (a crash after SMTP acceptance and before database confirmation can produce a duplicate). A sent status means SMTP accepted the message, not that the recipient read it.

Daily, weekly and monthly reports are enabled independently after the owner verifies their registered email and opts in. The default report hour is 08:00 in the business timezone (Africa/Kampala by default). Reports cover the previous complete day, previous Monday–Sunday week, and previous calendar month. When the worker runs continuously, weekly reports are queued Monday and monthly reports on the first of the month; on first activation or restart it catches the most recent closed period after the configured hour, not every historical missed period. It can send zero-sales reports too. The report is sent in the email body as text; the same structured data is available via the report endpoint.

Sales and collections are tracked separately, including customer repayments. For a UGX 70,000 sale with UGX 50,000 paid, gross sales are 70,000, checkout collections 50,000, and new credit issued 20,000. If that credit is repaid next day, the next day records 20,000 debt collections, not 20,000 new revenue. Reports include date range, sales count, discounts, tax, COGS, estimated gross profit before expenses, collection methods, manually recorded unverified collections, new credit, outstanding and overdue receivables at report close, sales by branch, and top five products.

### API integration (all paths under /api/v1)

Owner notification settings and delivery history require the tenant business owner role; the platform root and ordinary staff cannot view them. The recipient is the registered owner email, not a client-supplied recipient address. Verification here is specifically for the notification recipient, not general account activation.

| Method and path | Purpose |
| --- | --- |
| GET /notifications/settings | Retrieve recipient, verification state, toggles, report hour and timezone |
| POST /notifications/verify/request | Queue six-digit confirmation code; returns 202 |
| POST /notifications/verify/confirm | Confirm with {"code":"123456"} within 15 minutes; five incorrect attempts allowed |
| PATCH /notifications/settings | Update one or more fields: enabled, daily, weekly, monthly, low_stock, restock_updates, report_hour (0–23) |
| GET /notifications/outbox | Owner-only delivery metadata, paginated with limit/offset |
| GET /reports/sales-period?period=daily | Preview last complete daily/weekly/monthly report; optional branch_id, requires reports.view |
| POST /notifications/reports/{period} | Queue most recent closed opted-in period (202; returns same existing job if already queued) |
| GET /restock/suggestions?branch_id=... | List low-stock balances and suggested quantities, with any open order ID |
| GET /restock/orders?branch_id=... | List branch restock orders |
| POST /restock/orders | Create internal restock request; supply operation_id, branch_id, product_id, quantity, reason and optional supplier_name |
| GET /restock/orders/{order_id} | Retrieve a restock order |
| PATCH /restock/orders/{order_id} | Approve, mark ordered or cancel an order |
| POST /restock/orders/{order_id}/receive | Record partial/full reception using operation_id, quantity, unit_cost and reason |

The frontend settings flow is: fetch settings → request verification → enter code → enable notifications and select preferences → display delivery status. Owner registration alone does not enable sending. Request a fresh code if it expires; requests are limited to once per minute. The worker must be online to deliver the code. All new endpoints have typed response models in Swagger at /docs and /openapi.json. Use the supplied openapi.json for frontend client generation. Existing endpoints retain their original contracts.

Low-stock notifications are generated for active inventory-tracked products with existing branch stock balances at or below the configured reorder level. Repeated sales while stock remains low do not create repeated alerts; rising above the reorder level rearms the alert. Suggested replenishment is max(1, 2 × reorder level − available stock); owners/staff should review the quantity before committing to an order.

Restock workflow: requested → approved → ordered → partially_received (if applicable) → received. Unfinished orders can be cancelled; cancellation does not undo quantities already received. Inventory staff with stock.manage can create requests and post receipts for permitted branches; approval/ordering/cancellation requires stock.manage and reports.view. Only one open order per product and branch is allowed. Mark ordered with a supplier name before recording receipts. Receipts update stock and weighted-average cost and create an audited movement. The owner receives an email at each actual restock status/receipt change when that alert is enabled. These are internal records; they do not send supplier orders or make supplier payments.

## 6. Database and API testing

```bash
python -m pytest -q
alembic check
```

Tests default to a freshly created temporary SQLite database. To test with PostgreSQL, create a separate EMPTY test database (not production), then:

```bash
TEST_DATABASE_URL=postgresql+psycopg://pos:PASSWORD@127.0.0.1:5432/pos_test python -m pytest -q
```

Tests verify the partial-payment workflow, idempotent replays, repayment allocation, cash change, manual payment status, cross-tenant isolation, branch access, staff first-login flow, role/owner protection, refresh rotation, platform suspension, stock costing and insufficient-stock/credit rejection. PostgreSQL-only concurrency test attempts competing sales against one unit of stock. Notification tests also cover recipient verification, permission checks, report math and historical balances, period deduplication, low-stock alert episodes, restock transitions/receipts and outbox retries. Email delivery is simulated in the tests; live SMTP has not been configured or tested.

**Verification:** 52 functional tests passed on temporary SQLite, plus the PostgreSQL-only concurrency test was skipped. Alembic migration and schema consistency checks passed on SQLite, and PostgreSQL DDL was generated. Five additional backup tests passed. A real PostgreSQL 17.12 migration, encrypted backup and restore drill passed, including failure/retry and credit-balance checks. The full PostgreSQL suite (including concurrency) and a live VPS/off-server provider remain to be tested. No production security audit or load test has been performed.

## 7. Production and next phases

This package is for development/pilot testing. Before production:
- Consider opt-in administrator MFA and recovery codes in a later release; implement expiring invitations, stronger production edge abuse controls and independent security review. Set REQUIRE_VERIFIED_EMAIL only once actual SMTP delivery and onboarding are tested. Temporary passwords must be communicated securely. See ACCOUNT_SECURITY.md.
- Complete full PostgreSQL regression/concurrency tests, configure the backup destination, and perform live restore drills; do not use SQLite in production.
- Confirm role/branch design, customer cross-branch policy, currency/tax rounding, account credit defaults and allowed tender verification.
- Extend procurement with multi-GRN invoice matching, invoice variance approval, supplier credit pending refunds and advanced tax documents; add multi-location transfers/counts, units/batches, subscriptions, support and full reporting.
- The companion PWA includes a bounded offline grant and transactional queue synchronization. Global stock/credit reservation, trusted device time, extended batch/offline workflows and unattended background sync are not implemented; see OFFLINE_POS.md.
- Finalize required fiscal/tax workflows and payment integrations before enabling actual electronic collection.
- Production deployment needs TLS, restricted CORS, secure secrets/database, configured backup storage, regular restore drills and observability. Set ALLOW_REGISTRATION appropriately. Run migrations as a separate controlled deployment step. The provided Dockerfile starts the API but does not apply migrations or create root automatically.

No fixed payment gateway credentials, admin password or production database is included.


### v0.19.0 — Categories and multi-tier wholesale
See [CATALOGUE_PRICING.md](CATALOGUE_PRICING.md) for additive migration, optional per-item category management, automatic and manual wholesale prices, package conversion, offline compatibility, reporting, and API examples. Back up the database and deploy both v0.19.0 components together.
