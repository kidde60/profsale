# Product media, barcode and printer workflows — backend v0.6.0

## Upgrade
Stop writers and notification workers, take and verify a database backup, install new requirements,
then run `alembic upgrade head`. Revision `164ab062e4a2` adds the nullable
`products.image_revision` field and private `product_images` table. It preserves existing products,
barcodes, sale operations, and offline grants. The migration is forward-only; use a verified backup
if rollback is required. Restart backend/workers; deploy frontend v0.5.0 with cleared old shell caches
or reload after the updated service worker activates.

No new permissions are required. Photo and barcode changes require `products.manage` with all-branch
scope. Images, barcode previews and labels require `products.view`. Original receipt PDFs require
`sales.view` and authorized branch access. Tenant boundaries apply to every endpoint.

## API contract
All routes below are relative to `/api/v1`; see `/docs` for interactive OpenAPI and `openapi.json`
for the exported contract. Authenticate and supply the X-Tenant-ID header as for other endpoints.

| Method / route | Input / output |
| --- | --- |
| PUT /products/{id}/image | multipart/form-data, field `file`; JSON image revision and dimensions |
| GET /products/{id}/image?variant=thumbnail | authenticated JPEG; `full` for larger image |
| DELETE /products/{id}/image | remove both renditions |
| PUT /products/{id}/barcode | JSON `{"barcode":"4006381333931"}`; null removes it |
| POST /products/{id}/barcode/generate | existing value or a new unique store code |
| GET /products/{id}/barcode/preview?symbology=auto | genuine PNG barcode |
| POST /labels/pdf | bulk PDF of labels |
| GET /sales/{sale_id}/receipt/pdf?paper=80mm | PDF original sales receipt; 58mm, 80mm or a4 |

Sample label request:
```json
{"layout":"a4_60x30","include_price":true,"items":[{"product_id":"<product UUID>","copies":24,"symbology":"auto"}]}
```
The JSON catalogue contains only a nullable image revision, not bytes. The API resizes and sanitizes
one single-frame JPEG / PNG / WebP image per product; input is limited to 5 MiB and 16 million pixels.
Full and thumbnail are at most 1024 and 320 pixels on their longest sides, encoded as JPEG. Images are
stored in PostgreSQL as binary data, so include DB backups in capacity planning and consider an
authorized object-storage migration for large catalogues. Set a reverse-proxy request body limit
slightly above 5 MiB (multipart overhead) and use normal deployment rate limits.
Images and printable documents are private, not served by unauthenticated URLs or the service worker.

## Barcode workflow
Assign an existing manufacturer barcode at product creation or edit it after creation. Generate a
store-only Code 128 identifier beginning with LP if there is no assigned barcode. Generation does
not overwrite an assigned barcode. Values are unique per business, case-sensitive, printable ASCII,
up to 80 characters. Existing legacy values are retained; unsupported values must be replaced before
printing. Replacing/clearing the code invalidates old labels; also refresh offline authorizations
after material catalogue changes. Barcode values are not package-unit-specific.
Auto mode uses EAN-13, EAN-8 or UPC-A when the length and check digit are valid; otherwise Code 128.
Explicit EAN/UPC mode rejects invalid values. Generated codes are not official GS1 identifiers.
No guarantee of GS1 certification is implied. Scanner devices that act like a keyboard and submit
Enter can use the POS search field; barcode lookup has priority over SKU matching.
Offline tills use their authorized snapshot and prompt for quantity/selling unit after a scan.

## Printing
* A4 layout contains 24 labels of 60 × 30 mm in a 3 × 8 grid with cutting guides.
* Roll presets are 50 × 30, 60 × 40 and 100 × 50 mm; one PDF page is one label.
* Up to 100 distinct products, 100 copies per product and 240 labels per request.
* Long names are shortened and long SKUs may be omitted when price is printed; barcode data itself
  is never shortened. Dense barcodes are rejected instead of compressed below the minimum module.
* Use the matching physical paper size, 100% / actual size, no browser headers or footers, and
  test one label with the actual scanner before bulk printing. A4 is a defined grid, not a guarantee
  of compatibility with every pre-cut sheet.
* Printable original receipt PDF includes sale lines, quantities, total, amount paid, outstanding
  credit, payment method, tax, change and due date where applicable. It is a non-fiscal commercial
  receipt, not a statutory tax invoice or a fiscal device integration. Historical financial values
  remain the original checkout values even after debt repayment; business and branch display names
  reflect current settings. Local receipt print supports three width presets including offline
  provisional receipts; PDF download is available for confirmed online sales.
* The browser uses standard OS print dialogs; direct ESC/POS, WebUSB, Bluetooth, cash drawer and
  phone-camera scanning are not implemented. Actual printer/scanner compatibility and paper margins
  need hardware verification.
* Photos and label generation require online access. Offline receipt printing uses the local data
  and clearly marks unconfirmed records. No image bytes are stored in the encrypted offline vault.

Tests: `python -m pytest -q` covers photo normalization, upload limits, permissions, barcode
check digits, tenant uniqueness, PDF dimensions, labels, credit receipt immutability and prior
POS workflows. Physical scanning/printing is a deployment acceptance step.
