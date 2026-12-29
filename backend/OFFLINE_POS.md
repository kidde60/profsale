# Offline POS — backend v0.5.0 / PWA v0.4.0

## Release summary
This release adds a separate authorized offline checkout workspace, persistent encrypted local queue, server-side synchronization and auditable conflict resolution. It does not replace or weaken the existing online checkout, payment, procurements or inventory APIs. It is a pilot implementation, not a certified unattended payment system.

## Upgrade
1. Stop all writes and the email worker. Verify a PostgreSQL backup and restore before migration.
2. Keep the existing database URL, secret key, root administrator and SMTP configuration. Install the existing requirements.
3. Apply `alembic upgrade head` (revision 4051ef366395). Two new tables, offline_grants and offline_submissions, are added, with foreign keys and unique operation identifiers. Existing financial and stock records are preserved. The migration is forward-only; restore a verified backup if rollback is necessary.
4. Protected business owner roles receive offline.issue and offline.review. Existing staff roles are deliberately not elevated; the owner must grant offline.issue to authorized cashiers and offline.review to managers. New tenant Manager and Cashier templates include the appropriate permissions (Cashier gets issue only).
5. Deploy the new static frontend assets. Close old PWA tabs/windows and reopen to load the new service worker and modules. Use HTTPS in production or localhost for development. Confirm /api/v1/health and /docs.
6. Run the automated and manual smoke tests below before allowing real transactions.

## Cashier workflow

1. Log in online, choose a branch and open your own register shift. Click **Offline till** in the top bar.
2. Choose **Set up this device**. Give the device a label and set a maximum number and combined value of offline sales. Authorization lasts 1–12 hours; synchronize within seven days of issuance. Credit is opt-in, requires customer-view and credit-sale permissions, and can only use approved registered customers in the downloaded snapshot.
3. Choose a separate 12–128 character offline passphrase. The app encrypts its single-device vault (catalogue, quota snapshot, queue, receipts) with AES-GCM and PBKDF2-SHA256 (310,000 iterations, random salt and IV). Keys remain in memory, not alongside ciphertext; real API credentials are never stored in IndexedDB. Lock manually or after ten minutes of inactivity. Use one browser profile and device. On reload, click **Unlock or prepare offline till** on the login screen and enter the passphrase; no online login is needed to work within a previously issued grant.
4. Select products, packages and permitted retail/wholesale tiers, enter cash actually received and select an approved customer for any unpaid amount. Cash-only, partial cash-plus-credit and full credit are supported (subject to business settings). Snapshot quotas and the overall device cap are checked locally.
5. Save the sale. A unique operation ID and the exact sale/payment payload are committed to IndexedDB before a provisional receipt appears. The receipt is not a posted server or fiscal receipt. Print or retain its reference. Pending records survive reload in the same browser profile. Unsaved cart drafts do not.
6. On reconnect, while the offline till or receipt screen is unlocked and the issuing cashier is signed in to the same business, automatic sync retries queued sales using their original identifiers; **Sync now** retries manually including existing conflicts. If the app was fully reopened without a login, go back to online sign in, unlock the till and synchronize. There is no background sync while the app is closed or locked.
7. Monitor the queue: queued = saved locally; accepted = authoritative posted sale (stock, cash, customer debt and audit ledger updated); conflict = not posted; voided = explicitly reconciled by manager without posting. When all local items are accepted/voided and there are no drafts, close authorization. This removes the local vault, preserves all server records, and re-enables ordinary online checkout and shift closure. Authenticate and synchronize before the end of the till shift.

Example: UGX 70,000 sale; cash tender UGX 50,000; debt UGX 20,000. Until acceptance, the receipt is provisional and the owner reports do not yet include it. After synchronization the original shift gets UGX 50,000 cash applied, the customer's account gets UGX 20,000 debt and stock is deducted once. Repeating the exact request returns the recorded result without a second payment or deduction.

## Grant and conflict behavior
- One active offline grant per cashier shift enforced by a database unique index. Normal checkout on that shift is paused while active; other tills may continue online. A shift cannot close until its active grant is closed or explicitly revoked and all recorded conflicts are reconciled.
- Immutable server snapshot includes active non-batch catalogue, package factors, wholesale tier and minimum, tax, branch stock quantities and optionally enabled branch customers' available credit and terms. The server counts accepted unit consumption, customer debt and total value against the original grant. These quantities are quotas, NOT global reservations: other tills may consume available stock or credit in the meantime.
- Every synchronization uses the original authenticated cashier and business, the grant's device and shift IDs, current role/branch/tenant permissions and current stock, credit, price, tax and package validations. Sale posting and accepted submission/UUID receipt are atomic in a savepoint under the tenant write lock. Rejected validation records a conflict without partial stock/cash/credit changes. Duplicate UUID with modified payload is rejected.
- A server grant expiry bounds *declared* offline recording time; pending transactions made within that window may be submitted until the sync deadline. Device time is not cryptographically trustworthy. Offline authorization is not a server login token or hardware attestation, and immediate revocation cannot reach a disconnected device.
- Receipts, amounts and original local time are retained in offline_submissions and the immutable operation receipt. Main sales, payments, inventory and reports use actual server posting time. Credit due dates use current terms from posting date; the server checks the original credit-day terms did not change.
- Batch/expiry-tracked goods, discounts, mixed/noncash tenders, custom due dates, repayments, returns, adjustments, purchase, staff changes and other operations require connectivity. No live mobile-money payment is accepted offline.
- Server-issued grant may be closed after reconciling all known conflicts; manager revocation must explicitly document the reason. A lost device or storage failure may hide unsubmitted receipts; compare physical stock, cash and local/paper receipts before closing/revoking. If the original cashier cannot authenticate, do not impersonate them; use documented manual reconciliation and keep the local records.
- If stock was consumed or terms changed, manager should investigate and, if the legitimate stock/credit/price issue is corrected, have the original cashier retry unchanged. Alternatively, if actual goods/cash/debt have separately been reconciled, manager can void the unposted submission with a mandatory reason. Voiding never generates a fictitious sale, adjustment, refund or repayment. Accepted sales must use ordinary returns. Revocation cannot delete a server receipt or local vault.

## Endpoints (/api/v1)
| Method | Route | Purpose |
|---|---|---|
| POST | /offline/grants | Issue device grant and snapshot |
| GET | /offline/grants?branch_id=... | Own grants; manager branch-scoped list |
| GET | /offline/grants/{id}/submissions | Uploaded receipts and conflicts |
| POST | /offline/grants/{id}/sync | Submit exact OfflineSale envelope; accepted/conflict/voided result |
| POST | /offline/grants/{id}/close | Cashier confirms local queue empty, closes grant |
| POST | /offline/grants/{id}/revoke | Manager revokes with recorded reason |
| POST | /offline/submissions/{id}/void | Manager documents reconciliation of unposted conflict |

All operations require authenticated online API calls and X-Tenant-ID; the offline grant is not a replacement for live authentication when syncing. Swagger /docs shows input and output models. openapi.json and generated PostgreSQL schema are included.

## Manual browser and deployment acceptance checklist
- Install PWA over HTTPS/localhost; authorize a test till, confirm browser storage persistence if allowed. Enter a test sale while disconnected (including 70,000 / 50,000 / 20,000 credit), print provisional receipt, close/reopen browser offline and unlock. Confirm saved queue survives and wrong passphrase fails. Verify no cleartext login token or business snapshot in storage.
- Reconnect, sign in to original business/cashier, unlock, synchronize, check stock, cash, debt, receipt and owner reports. Simulate lost server response and retry; confirm exactly one posted sale. Open two tabs; a stale vault revision must reject the second concurrent write.
- Change stock or credit on another authorized till, or change retail price. Confirm conflict status, unchanged ledger, review and retry or manager void. Confirm normal checkout and shift closure are blocked while active grant/open conflicts exist. Revoke a test device; sync should reject further pending sales. Check delayed sync and expired local authorization.
- Existing automated backend suite (SQLite), fixed-point frontend calculations, encrypted payload tests, and real JavaScript API contract bridge are included. Browser IndexedDB and service worker end-to-end tests, live PostgreSQL concurrency, physical hardware, SMTP and deployment/security review remain required. Browser storage is not a backup; clearing site data, losing passphrase, device compromise or storage eviction can destroy local-only records. Use secure dedicated devices with tested backup/reconciliation procedures.

### Expanded catalogue in backend 0.15.0 / frontend 0.14.0
By default grants support 5,000 eligible products and 5,000 approved credit customers, subject to an 8 MiB serialized snapshot cap. The product and customer count limits are configurable (up to 10,000 each) and the byte cap is configurable up to 16 MiB. No partial snapshot is issued if the bounds are exceeded. Products are browsable in pages of 100; approved customers in pages of 48, with local search. See PERFORMANCE_V3.md for limits and target-device testing.
