# Super Admin and platform operations — backend v0.9.0 / frontend v0.8.0

## Purpose and activation
Profsale now includes a role-specific platform workspace in the same PWA (not a separate deployment). It complements the tenant POS, inventory and accounting workspaces. The platform dashboard uses real database aggregates; there are no fabricated dashboard records or sample customers in the ZIP.

Upgrade an existing system by stopping API writes and the email worker, making and verifying a backup, upgrading the Python dependencies if needed, and running `alembic upgrade head`. Do not reset an existing database. The forward-only revision `3c9cb12791f2` extends the protected platform-role constraint, creates four tables, and adds two opt-in email preferences. It preserves business data, accounting journals, subscriptions, root identity, and the one-root unique index. Existing roles retain their permissions; new roles are assigned only by root. Restart API and worker, and deploy the matching PWA. Refresh clients to update the public app-shell cache.

For a new installation only, follow README.md and run from the authorized backend console:
```bash
python -m app.bootstrap --email kgeorgewilliam60@gmail.com
```
Enter a strong unique temporary password at the hidden prompts; no password is included. Sign in through the regular PWA and change the temporary password. An existing root is not replaced, and an existing ordinary user with that email is not silently elevated. Never expose bootstrap as a public endpoint.

## Role permissions
Platform accounts are separate from tenant memberships. Even root cannot read a business's operational sales, products, customers or accounting API without an independently authorized membership. The UI exposes only the workspace available to the account; the backend enforces each permission independently.

| Role | Dashboard / tenant directory | Plans | Record confirmed terms | Tenant suspension | Support tickets | Publish notices | Health | Audit | Manage staff |
|---|---|---|---|---|---|---|---|---|---|
| root | Yes | create/edit | Yes | Yes | all/assign | Yes | Yes | Yes | Yes |
| tenant_admin | Yes | read | No | Yes | all/assign | Yes | No | No | No |
| billing_officer | Yes | read | Yes | No | No | No | No | No | No |
| support_agent | support only | No | No | No | view/respond/claim | No | No | No | No |
| technical_admin | health only | No | No | No | No | No | Yes | No | No |
| auditor | billing read-only | read | No | No | No | No | No | metadata | No |

Root can create staff with a temporary password, change non-root roles, and deactivate accounts. Password change is required at first login. Role changes and suspension revoke existing sessions; moving staff away from support or suspending them unassigns active tickets. Root cannot be suspended or re-assigned through the API.

## Platform dashboard and billing
- Tenant directory: business name/type, owner name and email, account enabled/suspended, subscription coverage, paid-until exclusive date, latest prepaid plan, and days remaining. Search business or owner; filter active (>14 days), expiring (1–14 days), expired (0 or fewer days), and unassigned (no recorded terms). A suspended business can still have paid coverage; these are separate states. Prepaid periods are contiguous and use each tenant's local date. Latest plan can be a future prepaid plan; open its Subscription dialog for the actual active plan and next term.
- Overview: registered businesses, enabled/suspended, recent registrations during the current Kampala calendar month, mutually exclusive coverage counts, up to 10 approaching expiries, support queue, actual recorded collections by currency, and operational checks as allowed by role.
- Billing collections: date range inclusive start/exclusive end, maximum 367 days, monthly overview based on Africa/Kampala. Currency totals are separate and are *recorded collections*, not accrued revenue or tenant sales. Date ranges use the record's confirmation timestamp; historical terms and plan snapshots are immutable. CSV exports are explicitly limited to the displayed 100-row page and protect spreadsheet text against formula interpretation.
- Root/billing officer records a confirmed external payment or authorized zero-price grant; no real collection or bank reconciliation is triggered. Root creates or changes plans. Renewal after expiry starts today; prepayment begins at the end of existing coverage. Existing expiry rules still allow sales, repayments and recovery but block adding staff/branches. Unassigned businesses have no trial expiry imposed automatically.
- Business owner can see own Subscription page and expiry banner. In Notifications, verify owner email, enable mail, then opt into subscription alerts. The worker queues at most one notice per latest term per stage (within 14 days, 7 days, 1 day, expired). Old queued notices are cancelled when the coverage or stage changes, or consent no longer applies.

## Support desk
1. A business owner opens Support desk, creates a ticket (billing, technical, account or general), supplies a subject/message and optionally a screenshot. Limit: 25 active tickets per business. Ordinary tenant staff have no access to support tickets unless a future policy explicitly delegates access.
2. Root, tenant administrators and support agents view the cross-tenant queue; filters include status, mine, unassigned. Root/tenant administrators assign or unassign any eligible active support staff. Agents can claim an unassigned ticket for themselves, and view/reply/update other tickets as authorized helpdesk members.
3. Threaded public-to-the-business-owner messages preserve author, timestamp and screenshot presence. First support reply moves an open ticket to in progress. Support can mark waiting for owner, urgent, high, normal or low priority. Owner reply to waiting-for-owner moves it to in progress.
4. Support marks resolved. The owner can reopen or accept/close. Closed tickets are final; open a new ticket for a subsequent issue. Repeated identical message/create operation IDs do not create duplicates.
5. Verified enabled owners can explicitly opt into support update emails, containing only ticket ID and sign-in instructions, not message content. Ticket updates also remain in the application. No email is sent to suspended businesses by the worker. A suspended owner retains the limited Support desk and Announcements workspace after sign-in, while all operational POS APIs remain blocked. Owners who are already signed in must refresh/sign in again after a suspension.
6. Screenshots: maximum 2 MiB before encoding, single-frame PNG/JPEG/WebP, maximum 16 megapixels, resized/re-encoded to JPEG (max 1024px) without original metadata. Only an authorized owner of that ticket's tenant or a platform helpdesk role can retrieve it via authenticated private no-store request. Never upload customer records, secrets, financial documents or passwords. Screenshot access is not public, and there is no arbitrary file, HTML or executable upload.

## Announcements and health
Root and tenant administrators publish all-business or tenant-specific notices with information, maintenance or urgent severity and an active time window. Notices appear in owner Announcements and a brief dashboard alert; suspended owners can also read them. Expiring and withdrawn notices are hidden from tenants. Notices are in-app, not a marketing email campaign.

Technical administrators and root see current API/database reachability, SMTP configuration status, last observed notification-worker heartbeat and lifetime outbox counts by status. A heartbeat is stale after max(300 seconds, 3 worker poll intervals); a completed cycle does not certify SMTP delivery or availability from users' networks. Workers record error when any tenant schedule fails. This is lightweight operational monitoring, not external uptime monitoring or alert paging. Use deployment logs/metrics and external monitoring in production.

Root/auditor view platform action metadata (actor, action, tenant/resource IDs and time), excluding ticket text and financial/operational tenant audit payloads. Audit includes tenant creation/status, platform staff/role, announcements, support and subscriptions. No impersonation, remote tenant login, arbitrary user password disclosure, or direct tenant sales/accounting access is added.

## API contract
The exact request and response schemas appear in FastAPI `/docs`, `/openapi.json`, and the generated file. All endpoints below are under `/api/v1`; use Bearer token and, for business endpoints, X-Tenant-ID. Platform calls do not require a tenant header.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /platform/dashboard | permission-scoped metrics |
| GET | /platform/subscriptions | search, status and paginated directory |
| GET | /platform/billing/collections | start/end aware timestamps, paginated payments and whole-range currency totals |
| GET | /platform/health | API/database, SMTP, worker, queue |
| GET | /platform/audit | platform metadata, pagination |
| PATCH | /platform/staff/{user_id}/role | root changes non-root role, revokes sessions |
| GET, POST | /business/support/tickets | list own tickets / create |
| GET, PATCH | /business/support/tickets/{ticket_id} | conversation / reopen or close resolved |
| POST | /business/support/tickets/{ticket_id}/messages | owner reply |
| GET | /business/support/tickets/{ticket_id}/messages/{message_id}/image | authorized private JPEG |
| GET | /platform/support/tickets | queue and filters |
| GET | /platform/support/agents | active support staff |
| GET, PATCH | /platform/support/tickets/{ticket_id} | thread / status, assignment, priority |
| POST | /platform/support/tickets/{ticket_id}/messages | support reply |
| GET | /platform/support/tickets/{ticket_id}/messages/{message_id}/image | authorized private JPEG |
| GET, POST | /platform/announcements | list / publish |
| PATCH | /platform/announcements/{announcement_id} | withdraw |
| GET | /business/announcements | current notices visible to owner |

Paginated lists and messages accept limit (1–200) and offset. Ticket create and reply accept operation_id (UUID), body (1–4000 characters), screenshot (optional base64 raw image bytes); create also accepts subject and category. Ticket IDs are UUIDs and are tenant-validated for all owner operations. Platform role changes accept role, not password. Notice creation requires operation_id, title, body, severity, starts_at/ends_at with time zones and optional tenant_id.

## Acceptance checklist and limitations
- Run backend tests in a clean disposable database and the real PWA API-client contract test. Verify permissions and role isolation including suspended owner support, ticket screenshot denial across tenants, duplicate-safe posts, new roles and session revocation, announcement audience and expiry, subscription and helpdesk mail eligibility.
- Upgrade a populated database on staging with backup; verify sales, accounting, existing root, subscriptions and foreign-key integrity.
- Before production: test actual PostgreSQL migration and concurrent workloads, browser/mobile installation and accessibility, real SMTP, printer/hardware and offline sync. Add request body limits and rate limiting on the reverse proxy, retention/secure deletion and backups for support attachments, secure root MFA/recovery, external monitoring, scaling and security review. The directory/dashboard currently scans all tenants to calculate local-date coverage and filters; suitable for pilot scale, optimize for very large deployments.
- No hosted deployment, payment gateway, automated collection, tax invoice issuance, P&L for platform business itself, or SLA escalation/notification paging is included. Subscription receipts are recorded terms; accounting reports inside each tenant remain separate.
