# Profsale — POS & Inventory Management System

**Current release:** Optional item categories and flexible quantity-based wholesale pricing. See pos_backend/PROFSALE_BRANDING.md for safe upgrade and offline compatibility.
Full-stack development package: Python FastAPI backend v0.19.0 and installable web frontend v0.19.0.

## Categories and wholesale release — v0.19.0
Optional categories can be created inline, edited, archived, restored and bulk assigned. Inventory, connected POS and new offline authorizations support category filters. Up to ten quantity tiers per item, with optional automatic best-tier selection, retain package conversion, authorised manual selection and partial-credit sales. New sale lines retain actual pricing and category; reporting includes before-return breakdowns. Run the additive Alembic migration after backup, deploy both components together and synchronize old offline sales before changing prices. See pos_backend/CATALOGUE_PRICING.md.

## Logout and confirmation release — v0.18.0
The account footer and authenticated offline till have a visible Log out button. Custom touch-friendly confirmation dialogs replace native JavaScript confirmations and preserve draft forms when cancelled. Online logout revokes the session where possible; offline logout clears local credentials without deleting the encrypted sales queue. Deploy the complete frontend dist/ with the existing API configuration and same web origin; service-worker shell cache v19 updates online. Do not clear browser storage with pending offline sales. Backend v0.17.0 remains unchanged; no migration.

## Speed and navigation release — v0.17.0
The overview uses a compact report path, authentication and tenant lookups need fewer database queries, and previously visited management pages can display a short-lived inert preview while fresh data load. All permitted navigation pages are available via the searchable mobile drawer. See pos_backend/PERFORMANCE_V4.md. Upgrade both components; no new migration.

## Mobile-first release — v0.16.0
The updated frontend prioritizes smartphone selling and management. Mobile operational record cards, fixed checkout controls, compact catalogue and offline till cart shortcuts preserve the current permissions and server workflows. Tablet navigation uses a collapsible drawer at 841–1180px; desktop retains its sidebar. Frontend only, no database migration. See pos_frontend/README.md for update and test details.

## Earlier release — paged management and shared monitoring
Inventory, customer management and POS customer selection now fetch bounded server-side pages and search across the tenant catalogue or branch customers. Whole-list totals stay accurate. Offline authorization supports larger bounded encrypted snapshots, and the till has local product and customer paging. Superadmin performance monitoring combines API workers. See [PERFORMANCE_V3.md](pos_backend/PERFORMANCE_V3.md) for migration, settings, limitations and VPS checks.

## Workspace performance release
The overview and till now load consolidated responses, histories are paginated, and form-only data is requested on demand. Updated responsive workspace, navigation and loading indicators. Upgrade both frontend and backend together and run the new Alembic migration. This release adds paged server search, durable asynchronous CSV exports, monitoring, VPS configuration and concurrent load tests. Start the separate report worker (python -m app.export_worker). See pos_backend/PERFORMANCE_V2.md for upgrade notes and test results; PERFORMANCE.md records the earlier baseline.

## VPS backup release
See pos_backend/VPS_BACKUPS.md for the Contabo-style VPS setup, systemd schedule, age-encrypted archives, rclone off-server verification, monitoring and safe recovery into a new database. No new migration or mandatory MFA. Optional MFA enrollment is deferred. Configure the real storage destination and perform restore drills before production.

## Account security release
See pos_backend/ACCOUNT_SECURITY.md for account verification, verified-email password recovery, session revocation, SMTP setup and protected-root console recovery. Verification enforcement is opt-in until SMTP and the account rollout are ready.

## Mobile release
See pos_backend/MOBILE_CHECKOUT.md for the phone-first workflow, checkout recovery, safe upgrade and testing requirements.

## Start locally (Mac/Linux)
Open the extracted folder in two terminals.

### Backend terminal
```bash
cd pos_backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
```
Copy the generated SECRET_KEY into .env. Set DATABASE_URL to your PostgreSQL database, or start the supplied development PostgreSQL container:
```bash
docker compose up -d db
alembic upgrade head
python -m uvicorn app.main:app --reload
```
For disposable local evaluation only, you can set DATABASE_URL=sqlite:///./local-test.db instead of PostgreSQL. Do not use SQLite for real transactions. If upgrading an existing POS database, stop writes, back it up and verify the backup, retain its existing settings and run alembic upgrade head. Read pos_backend/SUPER_ADMIN.md, ACCOUNTING.md, SUBSCRIPTIONS_AND_REMINDERS.md, PRINTING.md, OFFLINE_POS.md, ADVANCED_INVENTORY.md and FINANCE.md first: the migrations are forward-only and grant new permissions to protected tenant owners only. Owners should review existing staff roles.

### Frontend terminal
```bash
cd pos_frontend
npm run dev
```
No npm dependencies needed. Alternatively: python3 -m http.server 5173 --bind 127.0.0.1 --directory public.

Open **http://127.0.0.1:5173**; register a test business, create products, receive opening stock and open a till. API docs: **http://localhost:8000/docs**.

### Email terminal (optional for initial tests)
Configure backend SMTP credentials and sender in pos_backend/.env, then:
```bash
cd pos_backend
source .venv/bin/activate
python -m app.notification_worker
```
For report email, verify in Notifications before opting in. For login recovery, verify separately in Account security. Live SMTP is not preconfigured. Enable REQUIRE_VERIFIED_EMAIL=true only after live delivery and user onboarding are tested.

### Root administrator
Use the authorized backend console initialization command:
```bash
python -m app.bootstrap --email kgeorgewilliam60@gmail.com
```
Only run this if that is your confirmed POS platform root and no root has been initialized. Supply a strong unique password at the secure prompt; no credential is bundled. Root has protected platform access, separate from the tenant business owner. The root email is not automatically provisioned by frontend or database migration.

## What's included
- pos_backend/: updated Python API, 70 relational tables, 204 API operations, Alembic, SQL, OpenAPI, tests, SMTP worker, Dockerfile and PostgreSQL Compose setup.
- pos_frontend/: native JavaScript/HTML/CSS PWA source, build output dist/, manifest, icons, service worker, procurement/finance UI and client/checkout tests, optional API contract integration test and detailed instructions.

## New financial workflow
- Suppliers and purchases: multi-line orders, restock request linkage, partial goods received notes, matching supplier invoices, partial supplier payments, statements, purchase returns.
- Expenses: actual paid costs, cash shifts and separate reversals.
- Sales returns: explicit refund preview, credit-first allocation, refunds against original methods and sellable/damaged stock handling.
- Finance overview and email reports: net sales, expenses, estimated operating profit, refunds, supplier payables, unbilled goods and historical balances.

For details and API contracts see pos_backend/FINANCE.md. Frontend source and prebuilt dist are included in pos_frontend.

## Important release boundaries
This is a runnable development/pilot package, not a deployment or certified production system. FastAPI API and database are required for normal authenticated screens and authoritative financial writes. The new separate offline till supports encrypted local sales and synchronization under a pre-authorized device grant. The service worker caches public app shell only; an encrypted IndexedDB snapshot and queue are separate. No real payment gateways or fiscal/tax integrations. See pos_backend/OFFLINE_POS.md for operational restrictions, including non-reserved stock/credit quotas and provisional receipts.
No data or production credentials are included. The previous account-security release passed 52 functional backend tests (one PostgreSQL-only test skipped), 13 frontend tests, and headless Chromium at 360 and 1280 pixels for email-verification gate, recovery and device revocation using simulated account mail. An upgrade of a populated previous-release SQLite database preserved an existing session, credit account and prepared checkout. The earlier mobile checkout release also passed responsive/browser tests. This backup release passed the 52-test backend regression, five new backup tests, and a real PostgreSQL 17.12 encrypted backup and recovery drill. Physical phone camera, PWA installation, PostgreSQL concurrency, live SMTP, physical VPS and remote provider setup, printer hardware, independent security/load testing and optional MFA enrollment remain pending.

## Advanced inventory
The Advanced stock page provides batch expiry, stock counts, branch transfers and quarantine/disposal. Inventory adds packaging, wholesale prices and CSV/XLSX imports. Checkout and purchasing use the central stock ledger. See pos_backend/ADVANCED_INVENTORY.md for upgrade, endpoints, workflow and limitations.

## Offline operation
Open an online register shift, authorize the browser via Offline till and set a separate passphrase. Disconnect to record provisional sales. Reconnect and authenticate as the issuing cashier, unlock, sync, resolve conflicts and close authorization before closing the shift. See OFFLINE_POS.md for full details.

## Photos, barcode scanning and printer support
See pos_backend/PRINTING.md for catalogue media, label sizes, original receipt PDFs, online/offline boundaries and printer setup.

## Platform subscriptions and customer reminders
See pos_backend/SUBSCRIPTIONS_AND_REMINDERS.md. Create plans from the protected platform root and record actual externally received payments or explicitly approved free grants. No automatic electronic billing is configured. Enable reminders only after owner email verification and individual customer consent and confirmation. Start the SMTP worker to deliver them.

## Double-entry accounting
Review backend ACCOUNTING.md before activation. The ledger starts with confirmed opening balances and posts new transactions automatically; it does not recreate historical financial records. PostgreSQL is mandatory for production financial operations.

## Super Admin portal
Sign in with the designated protected root on the same PWA. The role-specific platform dashboard supports tenant and subscription oversight, billing collections, helpdesk tickets and screenshots, platform staff roles, announcements, audit metadata, and worker/API health. Owners see support and notices, with support access even during business suspension. Read pos_backend/SUPER_ADMIN.md for the full permission matrix and upgrade/acceptance checklist. Payment confirmation is still manual; automatic Mobile Money and formal tax invoicing are not included.
