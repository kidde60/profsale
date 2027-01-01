# Subscription management and customer credit reminders — v0.7.0

## Upgrade safely
Back up the production database, test restoring it, stop old API/worker writers, install the updated
requirements, and run `alembic upgrade head`. The forward-only migration
`d2fbce388731` adds `subscription_plans`, `subscription_terms` and
`customer_reminder_preferences`, extends `notification_preferences` and adds an optional
tenant-scoped customer link to `email_outbox`. Existing records and owner settings are retained.
Customer credit reminders are disabled by default for every existing and new business.
Deploy frontend v0.6.0 and restart the separate email worker using
`python -m app.notification_worker`. Reload the PWA after the updated shell is installed.

## Subscription operation
The protected platform root creates and edits plans (name, description, ISO currency, exact price
per term, duration in days, optional maximum active branches and optional maximum active staff
excluding the owner). No prices or plans are seeded; the platform owner chooses them.
Platform tenant administrators and auditors have read-only subscription access; billing officers may also record confirmed terms.
Business owners see only their own term and history. Ordinary staff cannot access subscription
billing records. The root bootstrap CLI remains protected and must run at the authorized
deployment console.

In Platform > Subscription plans, create a plan; in Platform > Businesses, open a business's
Subscription dialog. Record a term only after confirming the real external subscription payment
or approved complimentary plan. Choose a payment method and a unique actual reference.
The amount must match the plan price exactly. A zero-price plan requires the complimentary method,
with a unique internal grant reference. No customer POS tender, supplier payment, cash-register
movement, tax invoice, gateway collection, or automatic charge is created.

Terms are immutable snapshots of the plan, currency, price and limits, recorded with the authorized platform
actor and audit event. A fresh term begins today in the business time zone; renewing prepaid
coverage appends a term starting at the latest covered end date. The end date is exclusive.
Plan edits affect new terms only; a planned change takes effect from the next term's start.
Duplicate operation IDs with the same body and actor return the original term; altered replays
are rejected. Matching exact method/reference pairs cannot be used across two tenants.
There is no partial subscription payment, automatic proration, refund, cancellation or correction
endpoint in this release. Review entries carefully before posting.

Status: unassigned (legacy/unsubscribed), active, expired. No automatic plan is assigned to
existing or newly registered shops. Existing unassigned businesses retain current capabilities.
An active term limits creation of new branches, new staff and reactivation of inactive staff.
A downgrade cannot be purchased if current active counts exceed its limits. A later increase under
a current plan could mean the business is over a queued lower limit when it starts; no existing
records or staff are automatically removed, but growth remains blocked until within the new limit.
Expired terms block new branch creation and new/reactivated staff only; existing checkout,
repayments, returns, reports and offline reconciliation remain available. The independently
audited platform suspension control remains available to authorized platform admins.
Billing is not a revenue ledger for the shop and does not affect shop accounting.

### API
All paths relative to `/api/v1`. Bearer token; business routes additionally require X-Tenant-ID.
Swagger `/docs` and exported `openapi.json` describe the typed payloads.

| Method | Route | Access |
| --- | --- | --- |
| GET | /platform/subscription-plans | platform root/tenant admin/auditor/billing officer |
| POST | /platform/subscription-plans | root |
| PUT | /platform/subscription-plans/{plan_id} | root |
| GET | /platform/tenants/{tenant_id}/subscription | platform read |
| GET | /platform/tenants/{tenant_id}/subscription/history | platform read |
| POST | /platform/tenants/{tenant_id}/subscription/renew | root or billing officer |
| GET | /business/subscription | owner |
| GET | /business/subscription/history | owner |

Example plan body (illustrative only, not a seeded commercial price):
```json
{"name":"Basic","description":"One store","currency":"UGX","price":"100000","duration_days":30,"max_branches":1,"max_staff":3,"active":true}
```

## Credit reminders
The owner must first verify their owner email and enable notification delivery with SMTP configured.
In Notifications, enable opted-in customer credit reminders; choose the number of days before
due date (0–14, default 3), minimum repeat interval (3–30 days, default 7), and the existing
shared delivery hour. Preferences are per business; data is tenant-scoped.
In Customers & credit > Reminders:
1. Obtain explicit permission to email reminders from the customer, enter the address and confirm consent.
2. The worker sends a six-digit verification code, without any balance information. The consenting
   customer must voluntarily share it with authorized business staff. It expires after 15 minutes;
   five incorrect attempts are allowed and requests are spaced at least five minutes apart. Verification requests are limited to 50 per tenant and five per recipient per rolling hour.
3. Enter the code. Only then is the address verified and reminders enabled. Opt-out is recorded on
   the customer preference; pending messages are cancelled, and re-enrollment requires fresh consent
   and confirmation. A customer has no login or self-service opt-out link in this release; the email
   instructs them to contact the business to stop reminders. Staff should promptly record the request.
4. The worker uses the current outstanding balance of credit sales due within the chosen window
   or overdue, after repayments and returns; it sends one combined email per customer per minimum
   repeat interval. A zero balance or revoked permission cancels a queued reminder before SMTP claim.
   The scheduler stores only the generic reminder subject until claim; the worker recalculates amounts
   and rechecks authorization at claim time. There is still an unavoidable race between claim and
   actual SMTP delivery if a payment/opt-out is posted concurrently. Receipt of email cannot be guaranteed.
   Failed deliveries are retried by the existing outbox mechanism and sensitive message bodies are erased
   after successful or terminal delivery; SMTP can theoretically deliver duplicates after an uncertain response.
   The email asks customers to use existing payment arrangements and does not request PINs/passwords.

The verified reminder address is separate from the general customer contact email. Reminder
emails are not owner reports and do not expose other customers. The notification history shows
metadata, not customer debt details or verification codes. SMTP setup in README/.env.example is
required; no actual external confirmation or reminder is sent in automated tests.

| Method | Route | Access |
| --- | --- | --- |
| GET | /customers/{customer_id}/credit-reminders | owner |
| POST | /customers/{customer_id}/credit-reminders/verify/request | owner, verified global setting |
| POST | /customers/{customer_id}/credit-reminders/verify/confirm | owner, six-digit code |
| PATCH | /customers/{customer_id}/credit-reminders | owner, {"enabled":false} |
| PATCH | /notifications/settings | owner; customer_credit_reminders, reminder_days_before, reminder_repeat_days |

Implementation deliberately does not send SMS or WhatsApp or connect mobile-money/payment-provider
callbacks. These require agreed providers and sandbox credentials, verification, reconciliation,
secrets management and real deployment tests.

**v0.9 update:** See SUPER_ADMIN.md for consolidated monitoring, restricted billing officers, tenant directory, opt-in expiry notices and support desk. Root is still the only role that defines subscription plans.
