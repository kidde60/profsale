# Double-entry accounting — backend v0.8.0

## Upgrade and scope
Make and verify a database backup, stop all writers (API, notification worker, synchronization),
install the new requirements and run `alembic upgrade head`. The forward-only migration
`d149741593a7` creates accounting settings, ledger accounts, journal headers and journal lines.
Existing operational records are unchanged; every tenant begins with accounting **not activated**.
New permissions are granted only to protected owner roles. An owner may explicitly create or edit
an all-branch role with `accounting.view` and, for posting, `accounting.manage`. A branch-scoped
member cannot view tenant-wide accounting even if assigned those permissions. Activation and
period locking are owner-only. Deploy frontend v0.7.0 and reload the updated PWA.

PostgreSQL is the intended production database. SQLite is solely for temporary local evaluation;
its binary floating-point storage can reject existing operational exact decimal equality constraints
for some fractional invoices/returns. Do not use SQLite for real books. All ledger amounts are
Decimal with two decimal places and PostgreSQL NUMERIC(18,2). Test using a disposable PostgreSQL
database before production, including parallel checkout and locking.

## Accounting cutover (no invented history)
Open **Accounting > Review opening balances**. Review the current physical inventory carrying value,
stock in transit, outstanding customer receivables, supplier payables, and goods received not yet
invoiced. These come from the operational subledgers. Confirm actual physical cash (tills and vault),
bank balances, mobile-wallet balances, unsettled card/other tender amounts, remaining output tax
liability and unclassified stock receipt liability as applicable. Confirm no outstanding offline
device records, close all cashier shifts/grants and resolve known conflicts before activation.
The server rechecks a hash of the reviewed operational totals and locks the tenant during cutover.
The journal balances the reviewed assets and liabilities against opening balance equity.
Zero-balance businesses activate without a zero-value journal.

Only new events **after activation** generate journals. There is no fabricated backfill of sales
or purchases before cutover. Reports start at the business-local date of activation. On the same
date, the opening journal represents the reviewed cutover point; earlier POS activity that day is
included in operational opening balances rather than journal revenue. For existing businesses, close
the books at a deliberate operational cutoff; preserve prior reports and supporting records.
Other opening fixed assets, loans and equity reclassifications may be recorded through an authorized
noncash journal against opening equity. Review with your accountant before relying on the figures.
Opening balances cannot be overwritten or deactivated after posting.

## Posting rules
All automatic postings occur within the **same transaction** as the operational event, under the
existing tenant mutation lock. Failure rolls back the POS operation and every associated journal.
Each posting uses a unique tenant, source type and source ID; idempotent checkout and subsequent
replay return the existing result. Journal headers retain source IDs and actor IDs. Lines have a
single positive debit or credit, tenant-scoped foreign keys, and application-enforced balanced
totals. No API updates or deletes posted journals. The database constraints validate line shape,
uniqueness and scoping; the posting service checks cross-line balance. Restrict direct database
writer access in production.

| Event | Debit | Credit |
| --- | --- | --- |
| Sale (incl. full/partial credit) | Customer receivables, full tax-inclusive consideration | Net sales revenue and included output tax |
| Sale payment or later repayment | Cash/bank/mobile wallet or card/other clearing | Customer receivables |
| Stock sale | Cost of goods sold | Inventory |
| Customer return | Returns contra revenue and tax reversal | Debt reduction and original refund tender accounts |
| Sellable return | Inventory | Cost of goods sold |
| Damaged/service return | No stock entry for non-restocked goods | No stock entry |
| Procurement goods receipt | Inventory at actual rounded carrying value | Goods received not invoiced at GRN amount |
| Invoice linked to GRN | Goods received not invoiced | Supplier payables |
| Supplier payment | Supplier payables | Payment tender account |
| Supplier return | Payables reduction and actual refund tender | Supplier return variance; inventory decrease is posted separately |
| Expense/reversal | Expense or tender (reversal) | Tender or expense (reversal) |
| Opening stock posted after activation | Inventory | Opening balance equity |
| Standalone receipt/restock | Inventory | Unclassified stock receipt clearing |
| Stock count / adjustment | Inventory or count variance | Count variance or inventory |
| Dispatch / partial receipt transfer | Inventory in transit or destination inventory | Origin inventory or inventory in transit |
| Quarantine | Quarantine expense | Inventory |
| Disposal of already quarantined stock | No additional entry | No double write-off |
| Cash drawer closing variance | Cash or cash over/short | Cash over/short or cash |

Inventory is valued by the existing weighted-average base-unit cost. Posting takes the rounded
carrying amount change for each product/branch, not independently rounded line cost, to reconcile
the inventory control account to rounded operational balances. Differences between purchase receipt
amount, transfer line amount and the carrying value change go to inventory valuation rounding.
Partial transfer receipt releases the cumulative rounded value of the remaining dispatched
quantity, so the transit balance reaches zero exactly. Purchase return variance is the actual
vendor credit less the carrying amount removed. Returns after activation for pre-activation sales
or purchases post at the current posting date, not in fictitious old books; financial presentation
across a cutover should be reviewed.

No accounting posting is created by an unreceived purchase order or restock request. The supply
obligation is recognized at receipt. Supplier invoice posting date is when entered, not the
historical printed invoice date. Standalone stock receipt clearing must be reviewed and reclassified
by an accountant; it does not imply cash paid or a matched vendor invoice.

Shift opening/closing float and manual till cash-in/cash-out are assumed to transfer cash within
the business and are **not** fresh revenue/expenditure. Only actual till discrepancy posts to the
business-wide cash account. For external funds introduced or withdrawn, record a separate correct
manual journal (for example, owner capital or drawings) in addition to the physical register record;
do not duplicate sales, expenses, or supplier payments in manual accounting.

Cash-equivalent accounts are physical cash, recorded bank balance and mobile-wallet balance.
Card and miscellaneous tender clearing are assets pending settlement, not cash equivalents.
Noncash tender values are manually recorded, **not bank or Mobile Money verified**. Reconcile
against actual statements and post settlement journals when appropriate. Internal transfers that
net to zero across cash accounts do not create operating cash flow. Manual journals affecting
net cash require operating, investing or financing classification.

## Accounts, journals and reports
The activated tenant has 32 predefined accounts (asset, liability, equity, revenue, COGS, operating
expense and other income/expense); up to 500 accounts including custom accounts. System account codes
and definitions are protected; custom accounts can be created with an explicit statement section.
Five control accounts are reserved for operational workflows: customer receivables, inventory,
inventory in transit, supplier payables and goods received not invoiced. Manual journal creation
cannot post to these accounts, preventing unlinked subledger discrepancies. Correct errors via the
operational source workflow. Other accounts, such as tax, bank, capital, depreciation and expense,
can be posted by authorized all-branch accounting staff.

Post a manual journal of 2–100 distinct accounts, one positive side per line, and identical
debit/credit totals. Idempotent operation IDs reject changed replays. Reverse a manual journal once
with a new dated counter-entry; both records remain. Automatic sources cannot be reversed through
manual reversal. Period lock is owner-only, inclusive through a past date, not today, cannot move
backwards, and does not rewrite the journal. Delayed offline sales are recognized on accepted
server posting date rather than backdated into a locked period.

The frontend includes:
* Chart of accounts, journal listing and detail, create/reverse manual journals.
* General ledger by individual account with opening, closing and running debit/credit balance.
* Trial balance with opening balance, period debits/credits, ending balance and equality checks.
* Profit and loss (accrual net revenue less cost of sales and expenses), balance sheet
  (assets = liabilities + equity plus cumulative earnings), and cash-flow summary by operating,
  investing and financing classification; cash beginning includes reviewed opening cash when
  the period starts at the cutover date.
* Reconciliation of the five operational control accounts to current subledger values.
* Inclusive local-date report filters and browser print. Accounting is tenant-wide in a single
  configured currency. Branch ID is retained for posting reference, not a separate branch ledger.
  Existing branch operational reporting remains available.

Read reports are protected by the tenant lock for consistent financial snapshots; optimize
reporting/read replicas and sized tenants during production load testing. Journal list and general
ledger paginate 100 rows in the PWA (API limit up to 200), and general ledger running balance
continues across pages.

### API
All paths are relative to `/api/v1/accounting`. Bearer token and X-Tenant-ID required.
Swagger `/docs` and the supplied `openapi.json` contain typed request/response models.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | /status | activation/local date/locked through date |
| GET | /opening-preview | review current operational opening balances |
| POST | /activate | confirm actual opening funds & liabilities plus snapshot hash |
| GET / POST | /accounts | view / create chart accounts |
| GET / POST | /journals | list / post manual journal |
| GET | /journals/{entry_id} | journal detail |
| POST | /journals/{entry_id}/reverse | reverse a manual journal |
| POST | /periods/close | advance inclusive lock through a past date |
| GET | /reports/trial-balance?start=DATE&end=DATE | trial balance |
| GET | /reports/general-ledger?account_id=UUID&start=DATE&end=DATE | account transactions / running balance |
| GET | /reports/profit-loss?start=DATE&end=DATE | profit and loss |
| GET | /reports/balance-sheet?as_of=DATE | balance sheet |
| GET | /reports/cash-flow?start=DATE&end=DATE | cash flow |
| GET | /reconciliation | current control account checks |

### Testing and limits
Tests include partial credit and repayment, tax, customer returns, weighted-average cost, fractional
transfers, procurement liability and supplier returns, stock quarantine, cutover with legacy unpaid
sales/supplier receipts/transit, expense reversals, manual journals and period lock, cross-tenant and
branch permissions, offline replay and failure rollback. No historical data or production credentials
are embedded. Production PostgreSQL concurrency, browser/hardware, real bank and mobile-money
settlements, external statements, and regulatory/accounting acceptance remain unverified.

This is an operational double-entry bookkeeping release, not certification of statutory accounting,
tax or reporting compliance. It has no statutory tax invoice integration, input tax recovery,
bank feed or reconciliation import, automated depreciation schedule, payroll, foreign currency,
periodic retained-earnings close, formal financial-statement disclosures or external audit approval.
Subscription payments belong to the separate platform billing records, not the shop's general ledger.
