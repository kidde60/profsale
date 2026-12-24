# Account security and recovery — backend 0.11.0 / PWA 0.10.0

This development release adds user-level account email verification, password reset, device/session review and revocation. The previous tenant, branch, cashier, credit sale, inventory, reporting, offline till, support and manual subscription flows are retained. Account email verification is **separate** from a business owner's opt-in report and notification-email verification.

## Users and administrators
- Sign in and open **Account security** in the workspace sidebar (on a phone, open More). Review the account email, press Request code, enter the current password and then enter the 10-digit code from the account inbox. Codes expire after 15 minutes, have a 60-second resend cooldown and a maximum of five failed checks per issued code.
- The login screen has **Forgot password?**. Enter the account email, request a code and enter it with the new password. Only active, verified accounts without a temporary password requirement are eligible; the protected platform root is excluded. The request response is deliberately generic for known, unknown and ineligible emails. No actual email is sent to an unknown account. Reset revokes all existing online sessions and invalidates outstanding verification/recovery codes; sign in again. Choose a different 12–128-character password.
- Staff using a temporary password must change it first, then verify their own email. Tenant owners cannot reset global user passwords on behalf of other users. Accounts without verified email need authorized support; an automated unverified-account recovery procedure is not provided. Verification of a sales-report recipient is not account verification and does not activate password recovery.
- Active online sessions include browser-reported device name, sign-in time, last token refresh and expiry. The list displays up to 100 sessions. Confirm current password to sign out one other session or all other sessions. Changing your own password revokes all online sessions. Subsequent API calls using a revoked token are denied; already-running operations are not reversed. Device labels are not proof of a physical device identity or live location.
- Revocation does not remotely erase an offline till or data on a disconnected phone. An already-authorized offline grant remains bounded by the existing offline rules; managers should reconcile outstanding grants, and subsequent server access requires a valid session. Transaction records and payment state are not deleted.
- Confirmed checkouts remain server-side. Resolve pending checkout before changing a password from the POS interface; if session access is lost, use the previous branch and checkout history after signing back in.

## SMTP configuration and safe rollout
The API and notification worker share the same database and stable SECRET_KEY. Set SMTP_HOST, SMTP_PORT, SMTP_SECURITY (starttls or ssl), SMTP_USERNAME, SMTP_PASSWORD, SMTP_FROM_EMAIL in the **backend environment only**. Start the existing separate notification worker:

    python -m app.notification_worker

Account mail is transactional security email and does not depend on tenant subscription or report-email preferences. It uses a private queue and retries eligible messages with a lease, rather than blocking the API on SMTP. Codes are stored as keyed hashes and encrypted in the delivery queue using an independently derived AES-GCM key; plaintext exists briefly in worker memory for delivery. After confirmed delivery, cancellation, invalidation or expiry the ciphertext is removed; cleanup runs in the worker. SMTP may deliver a message twice during an ambiguous failure, but the code is still single-use. Never expose the queue, codes or secrets through an admin endpoint. The test-only mailbox helper is not a server endpoint.

New and existing accounts are initially unverified unless the user verifies in this release. By default REQUIRE_VERIFIED_EMAIL=false, so deploying this migration does not lock existing users out. After live SMTP delivery has been tested, users have access to their email, and administrators have communicated the rollout, set REQUIRE_VERIFIED_EMAIL=true to restrict workspace, platform and tenant endpoints until each user has verified. Auth verification, profile and logout routes remain accessible, and the first-login password-change gate still takes precedence. Production startup with verification required rejects missing SMTP configuration, but SMTP configuration alone does not prove deliverability.

Password reset always responds generically; without a configured worker no code will reach the inbox. Production verification requests provide a configuration error if SMTP is absent. Keep secret keys stable during rollout (rotating the key invalidates JWTs, existing HMAC codes and pending encrypted messages). Never commit .env, logs, SMTP credentials or a live database.

## Protected platform root
The designated root remains separate from tenant roles. Do not attempt email-only root recovery. If you control the deployment console and the existing active root account, run:

    python -m app.recover_root --email kgeorgewilliam60@gmail.com

Use that address only if it is the confirmed existing root. The command requires an interactive exact confirmation and hidden password entry, only changes the matching existing root, revokes online sessions, invalidates pending codes, records a console-recovery audit event, and requires a temporary-password change on sign in. It is not an HTTP endpoint and cannot create or elevate an account. Restrict shell, deployment and database credentials to authorized operators. First-time root creation remains the separate documented bootstrap command. MFA is not yet implemented.

## API (base /api/v1)
All new routes are in Swagger /docs and openapi.json. Bearer authentication is required except the password-recovery request/confirm routes. Tenant header is not needed for account routes.

| Method | Route | Body / result |
|---|---|---|
| GET | /auth/security | Account email, verified status, required gate and recovery eligibility |
| POST | /auth/email/request | password; 202 if accepted |
| POST | /auth/email/verify | code (10 digits as a string); verified result |
| POST | /auth/password-reset/request | email; generic 202 |
| POST | /auth/password-reset/confirm | email, code, new_password |
| GET | /auth/sessions | Current user's active online sessions |
| POST | /auth/sessions/{session_id}/revoke | password; another session belonging to the same user |
| POST | /auth/sessions/revoke-others | password; revoke all except caller |
| POST | /auth/change-password | Existing route; now invalidates outstanding codes too |
| GET | /auth/me | Existing fields plus email_verified and email_verification_required |

Requests are rate-limited using database-backed atomic fixed-window counters: login 120 per source IP and 15 per normalized email/15 min; recovery request 30/IP and 5/email/hour; recovery confirm 60/IP and 15/email/hour; authenticated verification requests 5/user/hour and code checks 10/user/hour. Session/password actions have their own per-user 15-minute limits. The worker removes expired challenges and old counters. The application uses the request client address as supplied by the trusted server; configure reverse-proxy trusted IP handling carefully. These are application-level controls and not a complete denial-of-service or credential-stuffing defense. Configure edge rate limits and monitoring, restrict public registration as appropriate, and use HTTPS.

## Upgrade and verification
1. Stop writes and workers, back up the existing PostgreSQL database and verify restoration.
2. Install updated backend dependencies (including cryptography), retain the existing environment/secrets, and run alembic upgrade head. Revision dd7497741569 adds two global auth tables and nullable account/session metadata; it does not recreate or clear existing tenant tables or credentials. Migration is forward-only; restore a verified backup for rollback.
3. Deploy the matching PWA frontend v0.10.0 and allow service worker shell cache v10 to activate after old tabs close. Configure the HTTPS API URL and CORS.
4. Configure SMTP and start the worker. Test email verification and recovery with an isolated pilot user before enabling REQUIRE_VERIFIED_EMAIL.

Tests: full temporary SQLite suite, new account recovery and abuse-limit tests, frontend token-rotation tests, real browser integration using a simulated test SMTP mailbox, and additive migration of a populated prior-release SQLite database with a pending credit checkout. Real SMTP delivery, PostgreSQL concurrency, phone/PWA installation and an independent production security review are still outstanding. Email verification is not MFA. A recovery notification after a successful password reset is not currently sent; enrollment and MFA recovery/recovery codes, password breach screening, registration invitation policy, edge protection, backup automation and security monitoring remain next steps.

Design reference: OWASP Forgot Password Cheat Sheet and Session Management Cheat Sheet (https://cheatsheetseries.owasp.org/).
