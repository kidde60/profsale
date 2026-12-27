# Procurement, expenses and returns — Backend v0.3.0

Development release for Profsale, paired with frontend v0.2.0. Adds 14 relational tables (42 total), with 94 documented API operations overall. Paths are prefixed by /api/v1. Swagger is available at /docs; openapi.json matches this version.

## Safe upgrade

1. Stop writes to your existing API and notification worker. Back up and validate the database. Retain your current .env (DATABASE_URL, SECRET_KEY and SMTP settings).
2. Extract the new backend, install requirements.txt, then run alembic upgrade head. Do not recreate or reset your database. The v0.3 migration includes new tables, a zero-default returned_total column on sales, revised net-balance check and new permission keys. It preserves original gross sales, receipt snapshots and prior payment allocations.
3. Restart API, worker and companion frontend with the new code. The migration is forward-only: it refuses a destructive downgrade. Plan rollback for your specific database; restoring a pre-upgrade backup would discard writes made after backup.
4. Existing protected tenant owners receive the new permissions. **Existing custom/staff roles are not silently elevated.** Owners should review roles and assign required permissions (sales.return, sales.refund, purchases.approve, supplier_payments.manage, etc.). Newly registered businesses receive updated role templates. Platform root remains separate.

Tested populated v0.2 SQLite upgrade with existing partial sale, payment allocation, customer ledger, inventory and roles: records and foreign keys preserved. PostgreSQL SQL generated; live PostgreSQL migration and concurrent-writer tests remain pending.

## Supplier profiles and purchasing workflow

The supplier directory holds name, contacts, address, payment days and active state. Statement totals and purchasing activity are branch-scoped. Tenant-wide supplier master editing requires an all-branch user with suppliers.manage.

1. Create supplier. Create purchase order (distinct active stock-tracked products, quantities and agreed tax-inclusive unit costs, optional delivery date).
2. Approve requested PO using purchases.approve, then mark ordered. These are internal records; the system does not transmit supplier orders.
3. Receive accepted quantities with purchases.receive and stock.manage. Partial deliveries supported. Receiving updates quantity and weighted-average stock cost once and creates goods received note (GRN). Same operation_id, actor and payload returns original result. Quantity above remainder rejected.
4. When an approved internal restock request exists for the item/branch, link its ID on the PO line with the exact unreceived request quantity. Restock status synchronizes from PO receipts; direct restock posting blocked for linked requests to prevent duplicate stock. For unlinked legacy orders use original workflow, not both paths. One open PO per item/branch is permitted in this phase.
5. Capture supplier invoice number and invoice date against GRN. Invoice amount is the GRN value, not an arbitrary browser value. Due date supplied or derived from supplier payment days. A GRN can be invoiced once. Before invoicing, its value is tracked separately as unbilled goods received. One GRN maps to one invoice; consolidated invoices across several GRNs, invoice cost differences, prepayments, tax and landed-cost allocation are later work.
6. Record actual payment against invoice, partial or full. Noncash manually recorded, not initiated or verified by a gateway. Cash requires actor's open shift in same branch and sufficient till cash. No overpayments.
7. Supplier statement shows original invoiced totals, recorded payments, credits, supplier refunds received, current/overdue payables, unbilled receipts and recent details.

Example: receive goods worth UGX 5,000,000, record supplier invoice(s) of equal total and pay UGX 3,000,000. Payable is UGX 2,000,000, not a retail expense or second stock movement.

### Purchase returns
Return references an invoiced receipt line, quantity, reason and unique operation ID. Repeated returns cannot exceed received quantities; available stock required. Supplier credit amount derived proportionately from original receipt value using cumulative rounding. Unpaid debt reduced first. Any paid remainder must represent actual refund received from supplier, with method and optional reference. Physical cash received posts a shift inflow. No automatic supplier refund request. A refund pending from supplier is not modeled; do not mark it received until actually received.

Inventory removed at current weighted-average cost. Difference between supplier credit and inventory carrying cost appears separately as purchase-return cost variance in operating profit estimate. Return does not rewrite invoice or GRN. UI estimates debt reduction/refund and supplies expectations so changed balances cause rejection.

## Operating expenses
Record category, description, paid amount, method, optional supplier/reference for actual operating expenses. Cash requires actor's open shift and sufficient balance; noncash is manual. Cash expenses reduce expected register cash. Supplier invoice payments must use supplier payment workflow rather than duplicating same payment as expense.

Posted expenses retained; authorized users can post full separately linked reversal with reason, optional reference, and actual returned cash added to a shift. Reversal only once. Use only for mistaken expense or actual payment reversal/return. Unpaid expense accruals, multi-step expense approvals, attachments, partial reversals and bank reconciliation are later work.

## Customer sale returns, credit notes and refunds
1. Select original completed sale and line(s), quantity and condition (sellable, damaged, or service).
2. Server calculates proportional line total and tax including original discounts and validates cumulative quantities. Preview shows debt reduction and refund by original methods; no financial mutation.
3. Credit-first: reduce outstanding debt on this specific sale; refund remaining value from amounts actually paid and allocated. Refunds reference original payment allocation IDs and never exceed original amounts less prior refunds. User must have sales.return and sales.refund if money is returned. Cash refund requires actor's open shift and sufficient cash.
4. App records cash refunds and manual noncash refunds, never initiates provider refund. Preview expectations prevent stale refund amounts/method allocation from silently posting. If response uncertain, use same operation UUID and payload; reconcile histories before attempting new operation.
5. Sellable goods return to stock using original cost snapshot; damaged goods do not enter sellable stock; services do not change inventory. Separate damage quarantine/batch handling is not implemented.
6. Original sales and receipt snapshots retained. Sale total stays gross; returned_total tracks posted returns; paid is net of refunds and outstanding net of debt reduction. Check: paid + outstanding + returned_total = total. Customer ledger records return/refund separately. Fully returned monetary sale has payment_status returned.
7. Exchanges are a return followed by new sale, not atomic dedicated exchange.

Example: original sale UGX 70,000, paid UGX 50,000, outstanding UGX 20,000. Returning entire item credits UGX 20,000 debt and records precisely UGX 50,000 refund from original payments. No extra sale. Sellable return restores quantity and reverses corresponding COGS.

## Reporting
- GET /reports/finance gives all-time branch summaries: gross original sales, returns, net sales excluding included tax, COGS adjusted for sellable returns, gross profit, expenses net of reversals, purchase-return variance, operating profit estimate, customer receivables, supplier payables, overdue payables, unbilled receipts, supplier payments/refunds and gross cash collections.
- Existing daily/weekly/monthly report endpoint and owner emails show returns, refund outflows/net collections, expenses, operating profit, supplier payables/overdue/unbilled goods, supplier payments/refunds. Closed reports recognize corrections on posting date; historical receivables/payables reconstructed from dated records, not today's balances. Original gross sales, top products and branch gross sales remain gross before returns.
- Operational estimates only, not audited financial statements or double-entry accounting. Purchases increase stock, supplier payments settle debt, customer repayment is not new sales. Cash collected is gross, distinct from net cash flow. Unrecorded costs excluded.

## API summary
| Method | Route | Response |
|---|---|---|
| GET, POST | /suppliers | Supplier list/create |
| PUT | /suppliers/{id} | Updated supplier / archive |
| GET | /suppliers/{id}/statement?branch_id=... | Statement and totals |
| GET, POST | /purchase-orders | Branch orders/create |
| GET, PATCH | /purchase-orders/{id} | Details/approval/order/cancel |
| POST | /purchase-orders/{id}/receive | GRN with lines |
| GET | /goods-receipts?branch_id=... | Goods receipt list |
| GET | /goods-receipts/{id} | GRN with invoice link |
| GET, POST | /supplier-invoices | Invoices/create |
| GET | /supplier-invoices/{id} | Invoice/payable |
| GET, POST | /supplier-invoices/{id}/payments | Payments/create |
| GET, POST | /supplier-invoices/{id}/returns | Purchase credits/refunds |
| GET, POST | /expenses | Expenses/create |
| GET | /expenses/{id} | Expense |
| POST | /expenses/{id}/reverse | Expense reversal |
| GET, POST | /sales/{id}/returns | Returnable items/return |
| POST | /sales/{id}/returns/preview | Non-mutating return estimate |
| GET | /sale-returns?branch_id=... | Branch sale returns |
| GET | /reports/finance?branch_id=... | Operational finance overview |

All new operations have request/response models in OpenAPI. Tenant + branch and individual action permissions are checked on server. Posting routes use tenant lock and operation_id idempotency. Non-posting operations use normal updates. Frontend must treat server errors as failures and never invent a receipt.

## Verification and remaining steps
16 functional tests passed (temporary SQLite); 1 PostgreSQL-only concurrency test skipped. Covers original credit sales, notifications/report dates and low stock, purchase order/restock link, partial GRNs and invoices, replay, supplier payments/returns, expense cash movement/reversal, partial sale returns, damaged goods, historical debt, mixed refund methods, stale preview, insufficient cash and staff access. Companion frontend contract script uses real FastAPI app and JavaScript API client against isolated SQLite and passed. Browser/mobile rendering, SMTP delivery, PostgreSQL concurrency/upgrade, actual payment gateway/fiscal integration and production security remain unverified. Full offline financial queue, advanced inventory and subscriptions remain out of scope.
