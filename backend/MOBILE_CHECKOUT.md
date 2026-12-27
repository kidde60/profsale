# Mobile checkout & transaction recovery (backend 0.10.0 / PWA 0.9.0)

## What's new
- Mobile navigation uses the same permission-filtered destinations as desktop. On phones, products and cart are separate views with a fixed cart total; touch targets and cash keypad support fast entry.
- Confirmed online checkout is prepared durably on the server, then submitted. A saved attempt is **not a sale** and does not yet reduce inventory, record cash or create debt. A sale exists only after the atomic submit succeeds.
- Each checkout has a unique operation ID, original cashier, branch, shift, exact tender/line payload and expected price. One prepared checkout is allowed per shift. Stock, tax/prices, credit limits and cash amounts are validated during submission. A changed price/total requires reconciliation and a new checkout, not silently recording a different amount.
- In POS, open **Checkout history** or **Review checkout** after a network interruption. Sign in again after refresh or session expiry, select the original branch and open POS. If the server already completed the transaction, open its saved receipt; otherwise verify the original payment and confirm it again **without collecting the money twice**.
- A manager holding `shifts.manage` may inspect branch attempts in Cash registers and cancel an outstanding attempt after reconciling payments. Only the original authorized cashier may submit. Cancellation neither refunds money nor reverses a sale that completed concurrently. Saved payloads are cleared on terminal states; receipts and audit history remain. The most recent 100 attempts are shown in the UI; the API supports pagination.
- A prepared checkout blocks other sales on that shift, shift closure and new offline authorization. The authorized encrypted offline till remains a separate provisional workflow. The server does not store unconfirmed in-memory cart items, and a disconnect before prepare reaches the server cannot create a sale. Existing sales clients remain supported but should migrate to the prepare/submit flow.
- The online camera scanner uses a locally vendored ZXing browser decoder. It requests a rear camera on explicit Start camera, decodes frames on the device and stops on close, scan, or hidden page; manual barcode/SKU entry is always available. Actual camera access requires a secure HTTPS deployment (localhost is allowed for development) and browser permission. Physical Android/iOS and camera testing remains necessary. A hardware keyboard-wedge scanner can use the product search field.
- Confirmed sale or repayment receipt text can be shared through the device's share chooser, copied or opened in WhatsApp to choose the recipient manually. It does not auto-send, include customer name/phone or verify mobile-money transfers. Long receipts can be copied or shared as a downloaded PDF where supported. Offline provisional receipts remain in the existing offline flow.
- Subscription collection remains manually recorded by the authorized super-admin/billing role. No payment API is integrated.

## API (base /api/v1; Swagger /docs)
| Method | Route | Purpose |
|---|---|---|
| POST | /checkout-attempts | Persist confirmed sale payload and expected_total |
| GET | /checkout-attempts?branch_id=…&status=prepared&scope=mine | Find saved attempts; optional status, limit, offset; branch scope requires shifts.manage |
| GET | /checkout-attempts/{id} | Retrieve status and prepared payload or completed receipt |
| POST | /checkout-attempts/{id}/submit | Atomically submit exact saved transaction; completed replay returns original receipt |
| POST | /checkout-attempts/{id}/cancel | Cancel prepared attempt with a reason; terminal status returned if already resolved |

Example prepare body: `{"sale":{"operation_id":"UUID","shift_id":"UUID","customer_id":"UUID","lines":[{"product_id":"UUID","quantity":"1"}],"tenders":[{"method":"cash","amount":"50000"}]},"expected_total":"70000"}`
If the customer's approved credit and inventory allow it, submitting records UGX 70,000 sale, UGX 50,000 cash and UGX 20,000 debt. Use the original operation ID for retries, never generate another one while an attempt remains unresolved.

## Upgrade
Back up and verify the existing database, stop writers/workers, deploy backend v0.10.0 and run `alembic upgrade head` (new revision b4e4eeed36c0). Deploy frontend v0.9.0 as a unit; close old browser tabs to activate shell cache v9. Set the frontend API base to the correct HTTPS endpoint and configure CORS for the deployed origin. On a phone, localhost points at the phone, not a developer's laptop. No new passwords, secrets or external payment credentials are required. Test on a disposable tenant before resuming real writes. Restore verified backups rather than performing a destructive downgrade.

Production acceptance remains necessary: PostgreSQL concurrency, interrupted requests across devices, customer receipt privacy, real camera and install behavior on Android/iOS, SMTP, printer hardware, security review and load testing. The development checks do not constitute a production deployment.
