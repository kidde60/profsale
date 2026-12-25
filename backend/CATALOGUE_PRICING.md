# Profsale v0.19.0 — optional item categories and quantity pricing

## Upgrade the backend and PWA together
1. Synchronize or reconcile pending offline receipts and recover any saved checkout before changing prices. Back up PostgreSQL and test restoration. Do not delete local encrypted PWA storage.
2. Keep the production DATABASE_URL, SECRET_KEY, SMTP configuration, root credentials and API URL unchanged.
3. Stop API writes and workers, update backend files, install dependencies, and run `alembic upgrade head`. Revision `19c8f4a26d71` extends existing tables in place; it does not re-create products or receipts. Existing categories become active, existing products keep their original single wholesale tier and manual pricing.
4. Restart API, notification/export workers; update complete frontend dist/ on the existing origin. Reopen all installed PWAs while connected; the static shell cache advances to v20. Existing encrypted vaults are not deleted; synchronize/close old authorizations and reauthorize before selecting new offline categories or prices.
5. Test pricing and credit sales in a staging tenant before enabling tiers. Rollback requires the verified backup, because dropping new sale-line history is unsafe.

## Category workflows
- Optional category in Create/Edit product; choose Uncategorized (null) at any time.
- Inline category creation from the item form creates the category first, then assigns it during product save. If product validation fails afterward, the category remains available for retry.
- All-branch catalogue managers can create, rename, archive, restore or bulk assign (up to 100 product IDs atomically). Archive blocks new assignments without deleting existing items. Existing assignments and all historical sales remain intact. Tenant-scoped category access and case-insensitive duplicate name checks are enforced under the tenant write lock.
- Inventory and connected POS category filters include Uncategorized. Archived categories remain visible in inventory; items in them are still sellable via all products/search. New offline authorizations include the categories and product category IDs, and support filtering without network access.

## Wholesale rules
- Optional base wholesale tier: both `wholesale_min_quantity` and `wholesale_price` must be set together.
- Up to nine **additional** tiers in `wholesale_tiers` (ten wholesale tiers total); minimum base quantities must strictly increase and prices may stay equal or decrease, never exceed retail.
- `wholesale_auto` defaults false to preserve existing behaviour. Enable per item to default authorised cashiers to automatic best eligible pricing. Cashiers can explicitly select Retail or Wholesale if they have the existing `sales.wholesale` permission; discount permission remains separate. No arbitrary price override is added.
- Highest qualifying threshold applies its per-base-unit price to the entire line. Quantity thresholds are per sale line, not per customer history or across separate product lines. Wholesale-only mode rejects quantities below its first threshold; automatic mode falls back to retail.
- Packages use base-unit conversions already supported by ProductUnit. The selected selling unit price is rounded base price times conversion factor; there is no independent package price table. Example: 1 bottle at UGX 1,000, 6 bottles at 900 each, 24 bottles at 800 each. A 24-bottle carton costs 19,200 and deducts 24 bottles. Cash, partial credit, and approved full credit follow existing rules.
- A connected, authorised operator with access to branch average-cost data sees below-cost warnings. These are advisory, not price blocks. Offline snapshots intentionally omit costs.
- Backend decides final prices and verifies saved checkout totals; offline sync verifies snapshot vs current pricing. Price-tier changes create reconciliation conflicts instead of silently repricing completed provisional receipts. Legacy authorizations with only the original tier remain compatible if that tier is unchanged.

## API changes
All paths below start with /api/v1. Use the existing Bearer token and X-Tenant-ID.
* GET/POST /categories — response adds active.
* PATCH /categories/{category_id} — optional name and active (archive=false, restore=true).
* PATCH /products/category — { "product_ids": ["uuid", ...], "category_id": "uuid or null" }.
* GET /products, /workspace/inventory, /workspace/pos, /workspace/catalogue — optional category_id: category UUID or literal uncategorized. Exact barcode scan intentionally bypasses filter.
* POST /products and PATCH /products/{product_id} — optional category_id, wholesale_auto, wholesale_tiers. Existing fields remain compatible. To disable pricing set wholesale_price and wholesale_min_quantity null, wholesale_tiers [], wholesale_auto false.
Example create:
```json
{
  "name":"Bottled water",
  "sku":"WATER-001",
  "base_unit":"bottle",
  "price":"1000",
  "category_id":null,
  "wholesale_min_quantity":"6",
  "wholesale_price":"900",
  "wholesale_tiers":[{"min_quantity":"24","price":"800"}],
  "wholesale_auto":true
}
```
* Sale line pricing_mode accepts retail, wholesale, auto. Actual applied mode, wholesale_threshold and category_name are snapshotted on new sale lines; prices on existing receipts are unchanged.
* Offline grants add categories and new pricing fields to encrypted snapshots.
* Reports /reports/sales-period add category_sales and pricing_sales, and CSV exports include the new report breakdowns and inventory category/prices. Category totals are gross sales (including tax, after discounts) and estimated gross profit **before returns** for the completed period. Category names reflect the snapshot at posting; unrecorded historical categories are reported as Legacy / not recorded, not guessed or backfilled. Report totals after returns continue to use the separate established summary. Email reports include up to 20 top categories, plus pricing-type breakdown.
* OpenAPI contract and PostgreSQL DDL reference regenerated; /docs is available as before.

## Acceptance and limitations
Disposable SQLite backend tests cover category scope, archive/restore, bulk assignment, multi-tier validity, automatic pricing, carton stock conversion, credit, reports, offline conflict/replay and legacy grant compatibility. Headless Chromium mobile workflow covers inline categories, filters, bulk assignment, archive, price threshold crossings, carton sale, partial payment and offline provisional sale. A previous-release populated SQLite DB containing an old sale, category and active grant was migrated and the old offline sale synchronized successfully. Live PostgreSQL/VPS, physical devices and live mail delivery still require staging acceptance. Additional tiers may be edited in the product form; catalogue CSV/XLSX import continues to accept the original single-tier columns.
