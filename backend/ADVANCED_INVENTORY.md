# Advanced inventory — backend v0.4.0 / PWA v0.3.0

## Upgrade checklist
1. Stop API writes and notification worker; back up PostgreSQL and verify a restore before proceeding.
2. Preserve the existing database URL, secret key, SMTP and root configuration. Install updated requirements (including openpyxl).
3. Run `alembic upgrade head` (revision 950b27bd55fc). It adds nine inventory tables and nullable sale/receipt fields. Existing products remain non-lot-tracked; previous receipts and operation records stay valid. The migration is forward-only. Restore the verified backup if rollback is necessary.
4. Protected business Owner roles get the new permissions. Existing custom staff roles are unchanged; owners must deliberately grant the appropriate permissions. New tenant role templates include the relevant inventory permissions.
5. Start FastAPI and the notification worker, update frontend static assets and refresh the PWA. Check `/api/v1/health`, `/docs` and run smoke tests before using a real till.

## Inventory workflows
All quantities in stock balances, counts, transfer, purchase, quarantine, sale-return and reporting records are **base units**. A package has a fixed positive conversion factor. Example: one crate = 12 bottles. Direct stock receipt cost is per selected package; the server converts that cost to the base unit. A purchase order remains expressed in base units. Package sale price is rounded to cents using the configured base price times factor. Wholesale is explicit, authorized and available only after satisfying the configured minimum base quantity per sale line. Checkout snapshots the entered unit, price, converted quantity and price tier; existing historical receipts remain unchanged.

For goods requiring expiration management, enable lot tracking when creating the product. Every normal receipt needs a batch code and expiry date, and a batch code cannot later acquire a different date in the same branch. Sales automatically use earliest expiry first (FEFO) from unexpired lots; expiry is valid through the printed date in the tenant's timezone. Stock balance shows physical stock separately from saleable stock. A return must identify the actual lot sold; an expired return cannot replenish saleable inventory. Existing products cannot be converted to lot tracking in-place.

Start a stock count by selecting one or more product/lot lines. Snapshot quantities and movement history are captured. Submit all physical counts, then approve to record the variance and costs. Original and actual counts remain visible, with linked adjustment movement IDs. If any related stock moved after the snapshot, approval is rejected; cancel and start again. An authorized owner can perform both stages; distinct-person approval is not enforced.

Transfer flow: request source > destination; dispatch deducts the source and makes goods in transit; destination receipt accepts all or part, using dispatch cost and batch/expiry information. Only the request can be cancelled. Source and destination branch permissions are checked independently. Unreceived balances remain in transit; lost-in-transit resolution is not yet available.

Quarantine removes damaged, expired or other non-saleable goods from normal stock. Disposing the full quarantine record does not deduct from inventory twice. Valuation distinguishes physical stock, saleable stock, expired stock, outgoing in-transit cost, quarantine cost and cumulative disposed cost. It uses branch weighted-average base cost, not batch-specific acquisition cost. Quarantine/stocktake costs are operational inventory adjustments; they are not yet posted into estimated operating profit or a general ledger. Damaged customer returns are non-restock returns, not separate quarantine records.

Import CSV or XLSX with a header row; at most 1,000 data rows and 2 MB. Columns: name, sku, price, barcode, category, base_unit, tax_percent, reorder_level, track_inventory, track_lots, wholesale_price, wholesale_min_quantity. Only name, sku, price are required. Use text cells for SKU/barcodes to preserve leading zeroes, existing category names, true/false flags, and decimal numbers without thousands separators. Formula cells are rejected in Excel. Preview validates each row, and apply validates again inside the transaction; duplicate SKUs/barcodes or any other validation error reject the entire import. Only new catalogue products are created, not opening stock.

## API overview
All routes are under /api/v1. Use UUID operation_id for transactional POSTs and X-Tenant-ID plus Bearer authentication. See Swagger /docs and openapi.json for request/response models.
- GET /product-units; POST /products/{product_id}/units; PATCH /product-units/{unit_id}
- GET /stock/lots; GET /stock/valuation; GET /stock/transfer-destinations
- GET/POST /stock/counts; POST /stock/counts/{id}/submit, /approve, /cancel
- GET/POST /stock/transfers; POST /stock/transfers/{id}/dispatch, /receive, /cancel
- GET/POST /stock/quarantine; POST /stock/quarantine/{id}/dispose
- POST /catalogue/import/preview and /catalogue/import
- Extended POST /stock/movements, POST /sales, purchase and restock receipt, and sale return endpoints.

## Remaining limitations / verification
- PWA installation and static shell caching work as in previous releases; authenticated data and financial writes still require connectivity. Durable offline sales and synchronization remain pending.
- Database migration and API integration exercised with SQLite; generated PostgreSQL SQL is included. Run live PostgreSQL concurrency/data migration testing and real browser/PWA user acceptance testing before deployment.
- Expiry is dynamically checked at sale/list time; existing low-stock alerts use saleable balances when stock moves. A dedicated scheduled expiry warning/digest has not been added. SMTP delivery and production environment testing remain unverified.
- No live payment gateway, fiscal integration, full accounting or product image upload.

**Subsequent release note:** v0.5 adds the separate offline till and synchronization; see OFFLINE_POS.md. The batch-tracked inventory workflow still requires connectivity.
