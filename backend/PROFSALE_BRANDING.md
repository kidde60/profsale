# Profsale branding release

**Backend 0.16.0 / frontend 0.15.0 / full stack 0.15.0**

Profsale is the new public name of the existing POS system. The supplied Profsale logo is packaged locally in the frontend, including the original artwork and derived symbol icons for the browser, installable PWA and navigation. The UI uses the logo's blue and indigo colours with white/light slate surfaces; semantic success, warning and danger states remain distinct. No remote fonts or images are required.

## Upgrade

1. Stop writing sales briefly during the release upgrade, back up the existing database, and preserve your deployment settings including database URL and secret key.
2. Deploy the new backend code and rebuilt frontend together. There is no new database schema revision for this branding release. Run `alembic upgrade head` to confirm all previous releases are applied. Restart the API and existing workers as usual.
3. Open the PWA while connected to the internet and close/reopen its tabs after its new service worker has installed. Browsers may refresh the installed home-screen icon/name asynchronously; do not clear browser data or uninstall a PWA with an unsynchronized offline queue. Use the same origin and browser profile to keep the existing authorized offline vault.
4. Confirm the page title and logo, API docs (/docs), email templates, and a test receipt or export. The same tenant-specific business names, data, staff roles, account credentials and sales history remain in place.

## Compatibility

The existing PWA manifest ID, IndexedDB database name, authenticated-encryption additional data string, receipt paper local-storage key and shell cache namespace intentionally remain compatible with the prior release. Changing those identifiers could lose access to local data or create a second installed app. The cache version advances to v15 and includes the new artwork. Existing server users, paths, database names, systemd service filenames, backup configuration and archives may retain their historical technical names; no renaming or provisioning is required. Existing historical documents and already-queued email messages are not retroactively renamed. Existing tenant business names are preserved.

No production host has been reconfigured by this package.

## Validation
The static PWA build passed all 20 JavaScript unit tests. Browser tests checked desktop and 360px login logo rendering, no horizontal overflow, manifest identity, the logo cached in the service worker, and loading it on a disconnected reload. The mobile checkout flow at 360px/390px and desktop, SKU scan, partial credit (UGX 70,000 total, 50,000 paid, 20,000 outstanding), receipt and saved checkout recovery also passed on a disposable API/database. Backend regression results are recorded in the release handoff. No production deployment or operating-system home-screen icon refresh was tested.
