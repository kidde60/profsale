# Profsale — automated database backup and VPS recovery
Backend 0.12.0 / frontend 0.11.0

## Architecture and defaults

Deploy the API, notification worker, PWA and PostgreSQL on a Linux VPS (e.g. Contabo). Run the backup agent as a separate, restricted host service; do not run it in a request handler or allow tenants to download backup files. PostgreSQL's consistent logical dump covers all tenants, sales and their payments/credit balances, stock, accounting, subscriptions, support records, and images/attachments stored in the database. It does not require stopping ordinary transactions. For large databases measure the duration and disk/IO impact.

| Layer | Default |
|---|---|
| Database backup | Every 6 hours: 01:00, 07:00, 13:00, 19:00 Africa/Kampala |
| Local archive | Encrypted PostgreSQL custom-format dump, 7 days, minimum 4 successful copies |
| Off-server archive | Encrypted copy via rclone; verify uploaded ciphertext by reading it back and hashing |
| Off-server retention | Configure 30–90 days at the independent destination, preferably versioning/immutable retention |
| Restore drill | Monthly into an isolated new database; confirm actual records and application behaviour |
| Monitoring | Authorized platform System monitoring page; stale threshold 8 hours, systemd journal and independent uptime/job monitoring |

The local service creates a private staging dump, checks its archive contents, encrypts it using age and a recovery public key, authenticates the manifest using HMAC-SHA256, then publishes atomically. An off-server upload failure does not remove the local archive. Subsequent runs retry pending uploads; they do not delete local copies that have not been verified remotely, or delete remote objects. Monitor free disk capacity if the destination is unreachable. Remote retention is not managed by this script. A successful status means a checked local archive and verified remote bytes, not that a full application restore has been performed.

A daily provider VPS backup (if purchased and available for your plan) provides a second recovery layer, not a replacement for the portable database archive. Contabo snapshots are not a substitute for backups. Do not keep your only copy on the same VPS or even the same failure domain. The initial configuration must specify a real independent remote; a local-only trial is explicitly supported but is insufficient for disaster recovery.

Recovery point objective: approximately six hours plus backup duration if all scheduled jobs succeed; outages or failures can increase data loss. This is not continuous WAL archiving/point-in-time restoration. Unsynced offline tills, files outside PostgreSQL, app secrets, deployment configuration, TLS and cluster-level roles are not included. Keep separately protected, versioned deployment and configuration copies (including the existing application secret), and rebuild database roles/grants independently. Keep both recovery keys separately from the backup destination.

## 1. Install on the VPS
Example Debian/Ubuntu setup using the provided systemd units. Replace example paths, database names and hosts as appropriate. Deploy the trusted backend source under /opt/ledgerpoint/pos_backend; service code must be root-owned/non-writable by the backup service user. Install the PostgreSQL client tools of the same major version as the production database (the example Compose file uses PostgreSQL 16). Verify pg_dump and pg_restore versions. Do not expose PostgreSQL port 5432 to the public internet. For the supplied database container, port 5432 is bound to loopback only.

```bash
sudo apt update
sudo apt install python3 age rclone postgresql-client
pg_dump --version
pg_restore --version
sudo useradd --system --user-group --home-dir /var/lib/ledgerpoint-backups --shell /usr/sbin/nologin ledgerpoint-backup
sudo install -d -m 0700 -o ledgerpoint-backup -g ledgerpoint-backup /var/lib/ledgerpoint-backups
sudo install -d -m 0755 -o ledgerpoint-backup -g ledgerpoint-backup /var/lib/ledgerpoint-backup-status
sudo install -d -m 0750 -o root -g ledgerpoint-backup /etc/ledgerpoint-backup
```

On a dedicated POS PostgreSQL cluster, connect as a database administrator (e.g. inside the database container) and provision the read-only role. Set a unique password interactively; do not place it in source code, shell history or frontend. Restrict the connection to the POS database and loopback using PostgreSQL access configuration. The built-in pg_read_all_data role can read data in other databases to which it can connect; use explicit per-schema grants and matching default privileges from the migration role if the cluster is shared.

```sql
CREATE ROLE ledgerpoint_backup LOGIN;
\password ledgerpoint_backup
GRANT CONNECT ON DATABASE pos TO ledgerpoint_backup;
GRANT pg_read_all_data TO ledgerpoint_backup;
```

Create /etc/ledgerpoint-backup/pgpass with an interactive editor, owner ledgerpoint-backup and permissions 0600. The format is host:port:database:username:password (escape literal colons and backslashes in passwords according to libpq rules); e.g. 127.0.0.1:5432:pos:ledgerpoint_backup:YOUR_UNIQUE_PASSWORD. The role must not have superuser, write, or role-management privileges.

## 2. Create encryption and authentication keys
On a separate trusted recovery workstation, not the production VPS:
```bash
umask 077
age-keygen -o ledgerpoint-recovery.key
age-keygen -y ledgerpoint-recovery.key
openssl rand -out ledgerpoint-manifest.key 32
```
Save redundant secure copies of both keys (and the key-to-backup mapping if rotated). The public recipient printed by age-keygen -y is safe to install on the VPS. Never copy ledgerpoint-recovery.key to the production VPS. Transfer the 32-byte manifest key securely to /etc/ledgerpoint-backup/manifest.key, owner ledgerpoint-backup, mode 0600. Do not put either key in the archive storage bucket, in the API's environment, or in Git. Losing the private age key makes the encrypted backups unusable. Losing the manifest key prevents authentication by the supplied restore utility.

## 3. Configure independent storage
Choose a separate S3-compatible bucket/provider or a separate secured SFTP server with enough capacity for the required retention. Create an isolated credential with the smallest required read/list/create permissions; do not grant deletion if avoidable. Enable destination-side versioning/retention or object lock if supported, and set a suitable retention lifecycle. Set a separate remote prefix for this production installation. Do not use a local filesystem remote as production off-server storage.

```bash
sudo rclone config --config /etc/ledgerpoint-backup/rclone.conf
sudo chown ledgerpoint-backup:ledgerpoint-backup /etc/ledgerpoint-backup/rclone.conf
sudo chmod 0600 /etc/ledgerpoint-backup/rclone.conf
```
Name the remote pos-offsite or change BACKUP_REMOTE accordingly. For SFTP, store the restricted SSH identity and trusted host key configuration under a service-readable protected directory (the service cannot access home directories). Test access as the dedicated backup user. Destination subscriptions, policies and credentials are provisioned at deployment; none are bundled.

## 4. Configure and activate the job
```bash
cd /opt/ledgerpoint/pos_backend
sudo install -o root -g root -m 0600 ops/backup/backup.env.example /etc/ledgerpoint-backup/backup.env
sudoedit /etc/ledgerpoint-backup/backup.env
sudo install -m 0644 ops/backup/systemd/ledgerpoint-backup.service /etc/systemd/system/
sudo install -m 0644 ops/backup/systemd/ledgerpoint-backup.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start ledgerpoint-backup.service
sudo journalctl -u ledgerpoint-backup.service -n 50 --no-pager
```
Set PGHOST, PGPORT, PGDATABASE, PGUSER and PGPASSFILE, the public BACKUP_AGE_RECIPIENT and BACKUP_REMOTE in the environment file. BACKUP_REQUIRE_OFFSITE=true means a missing or failed off-server copy fails the job even when local data was saved. Only for a deliberate first local drill, leave BACKUP_REMOTE blank and set BACKUP_REQUIRE_OFFSITE=false. After a successful first off-server copy, enable the timer:
```bash
sudo systemctl enable --now ledgerpoint-backup.timer
systemctl list-timers ledgerpoint-backup.timer
sudo systemctl status ledgerpoint-backup.service
```
Confirm the timer in EAT and check the genuine destination contains separate per-run directories with database.dump.age and manifest.json. If the path differs from /opt/ledgerpoint/pos_backend, adjust ExecStart in the unit. Keep the default backup and status paths or update systemd ReadWritePaths too. The clock must be synchronized. Enable independent alerting for missed jobs, failures and low free disk; the UI alone cannot notify anyone if the VPS is completely offline. Backup failure email notifications are not wired in this release.

## 5. Superadmin monitoring
For a host-native API set BACKUP_STATUS_FILE=/var/lib/ledgerpoint-backup-status/status.json and BACKUP_MAX_AGE_HOURS=8 in the backend environment. For a containerized API, mount only the status directory as a read-only bind mount (not the individual file, because the writer replaces it atomically):
```yaml
# fragment for your API service
volumes:
  - /var/lib/ledgerpoint-backup-status:/backup-status:ro
environment:
  BACKUP_STATUS_FILE: /backup-status/status.json
  BACKUP_MAX_AGE_HOURS: "8"
```
Restart the API and open Platform → System monitoring. The existing GET /api/v1/platform/health includes the backup field in /docs. Only authorized platform operators can see sanitized status; the API does not read, download, delete or restore backups. No backup private keys, remote credentials, or archives are mounted into the API. This is not a tenant-visible export.

## 6. Verify and recover on an isolated recovery cluster
1. Preserve the surviving original system. Stop production writes/workers before a disaster cutover; do not restore over a live database. Provision PostgreSQL of a compatible version on an isolated new VPS/cluster. Obtain the matching source/release, configuration, secrets and database grants separately.
2. Retrieve the desired complete backup directory from the independent remote using a trusted recovery operator. Example: rclone copy pos-offsite:ledgerpoint-backups/<backup-directory> /secure/recovery/<backup-directory>. Retrieve the corresponding private age identity and manifest key from their separate secure store.
3. Use encrypted recovery disk space (including TMPDIR for the plaintext temporary archive) with mode 0700; ensure both key files are mode 0600. Verify without making database changes:
```bash
export BACKUP_MANIFEST_KEY_FILE=/secure/keys/ledgerpoint-manifest.key
export TMPDIR=/secure/recovery/tmp
python3 ops/backup/restore.py /secure/recovery/BACKUP_DIRECTORY --identity-file /secure/keys/ledgerpoint-recovery.key
```
4. Set PGHOST, PGPORT, PGUSER and PGPASSFILE for the isolated recovery server. Use a restricted recovery role with temporary CREATEDB and sufficient rights to restore the schema. The following generates a new unique ledgerpoint_restore_* database; it never overwrites or drops an existing database. A failed restore can leave an unused new database for investigation.
```bash
python3 ops/backup/restore.py /secure/recovery/BACKUP_DIRECTORY --identity-file /secure/keys/ledgerpoint-recovery.key --restore-new-db
```
5. Review the reported row counts; establish application grants/ownership, validate Alembic revision and use the matching app release in an isolated smoke test. Check users, permissions, recent sales, credit balances and payments, stock, journal entries, subscriptions, support and reports. Compare the capture time to the outage and reconcile newer receipts, cash and payment records, including provisional offline till records. Disable or manually reconcile pending email/support jobs to avoid duplicate messages. Perform a real restore drill at least monthly. Revoke temporary CREATEDB.
6. Before an authorized disaster cutover, revoke all restored login sessions, invalidate pending authentication challenges and review offline/device grants, restored account permissions, password changes and verification changes since the snapshot. For this release, the following is an example guarded transaction on the **new recovery database only**; review the applicable migration and execute through the recovery administrator:
```sql
BEGIN;
DO $$ BEGIN IF current_database() !~ '^ledgerpoint_restore_' THEN
  RAISE EXCEPTION 'Not a generated recovery database'; END IF; END $$;
UPDATE user_sessions SET revoked = true;
UPDATE auth_challenges SET code_hash = NULL, encrypted_code = NULL,
  used_at = now(), delivery_status = 'cancelled', claim_token = NULL, lease_until = NULL
WHERE used_at IS NULL;
COMMIT;
```
7. After review, set the API/worker DATABASE_URL to the validated recovery database (and backup PGDATABASE to the new production database), bring the application up under HTTPS, confirm all critical flows and re-enable workers and backups. Keep the previous database/archive for investigation. Do not toggle the original database automatically. Verify the first post-cutover off-server backup.

## 7. Development verification
Run the portable drill only in an isolated development environment, never against production. It starts a new private temporary cluster and uses a local rclone remote as a substitute for independent cloud storage. Install PostgreSQL server/client, age and rclone first; provide a backend virtual environment containing the project's requirements.
```bash
LEDGERPOINT_BACKUP_TEST_ONLY=1 POS_PYTHON=/path/to/venv/bin/python bash ops/backup/tests/integration.sh
```
The release drill used real PostgreSQL 17.12 and demonstrated migration, encrypted backup, ciphertext verification, recovery to a new DB with a 70,000 UGX sale, 50,000 UGX paid and 20,000 UGX owed unchanged; archive corruption rejected; off-server upload failure retained the local copy and the next run retried successfully. No live VPS, billing, independent S3/SFTP, production backup size, or disaster outage has been tested. The full PostgreSQL concurrency test remains outstanding. Two-factor authentication is not mandatory; optional MFA enrollment and recovery codes are deferred.

## References
- PostgreSQL pg_dump: https://www.postgresql.org/docs/current/app-pgdump.html
- PostgreSQL pg_restore: https://www.postgresql.org/docs/current/app-pgrestore.html
- age: https://age-encryption.org/
- rclone: https://rclone.org/docs/
- systemd timer: https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html
