# Current status

Last updated: 29 December 2026. Update this file at the end of each work session.

## Repository

- Branch `main` tracks `origin` (`hkhlifo/School-Management-Software-WebKoder-2026`). `upstream` is `webkoder2026-del/school-management-sofftware` and is public.
- Component 03, the fixes after it, Phase 2 (school communication emails), Phase 3 (production preparation) and the Next.js upgrade are merged. On 29 December 2026 `main`, `origin/main` and `upstream/main` were all at `22f28fe`, the merge of pull request #3. The earlier fixes are listed under "Changes after `8f2ec31`".
- All code on `feature/next-work` is in `main`.
- Work on feature branches and commit after each major change, but only with explicit approval.
- No CI/CD workflows exist. `backend/scripts/start_prod.sh` runs the migrations, the bootstrap and Uvicorn. `backend/scripts/start_ses_worker.sh` runs the SES worker.

## Component status

The detailed tracker is [docs/notifications/implementation-tracker.md](docs/notifications/implementation-tracker.md).

| Component | State |
| --- | --- |
| ERP core: academics, fees, POS, portals, multi-tenancy (migrations 001–012) | Implemented |
| 02A–02D notification database, recipients, email verification, bulk invitations, reminders, dashboard | Implemented and verified |
| 02E database security (migration 019 principal-per-school) | Implemented locally. Staging validation, credential rotation and proxy log checks are open |
| 04A/04B outbox processor and worker | Verified in simulation |
| 05–09 attendance, fee reminders, payments, push, communications dashboard | In-app and simulation parts verified |
| 03 Amazon SES | Code complete. AWS provisioned. SES production access denied. Live sending off |
| 10 Integration and security testing | Not started |
| 11 School communication emails (Phase 2) | Implemented and tested locally 29 December 2026, including the screens in a browser |
| 12 Production preparation (Phase 3) | Implemented and tested locally 29 December 2026. External steps are open |

## School communication emails (Phase 2)

All of these use the existing outbox, the SES worker and the school's own verified sender. No email is sent inside a web request.

| Email | When it is queued | When it stays silent |
| --- | --- | --- |
| Fee reminder | On the days before, on and after the due date that the school chooses, from the hour it chooses | The fee is paid, the date changed, or the due date is not confirmed |
| Absence or late arrival | When the teacher finalizes the register | The register was corrected, or the day is more than 3 days ago |
| Payment receipt | After a payment is recorded | The payment was refunded or reversed |
| Refund or reversal | After an administrator or principal records it | For a reversal, when the parent never got the receipt |
| Homework set, changed or cancelled | 10 minutes later, or at 08:00 on a later start day | Drafts and past due dates. Only parents who were told hear about a cancellation |
| Exam schedule published, changed or cancelled | 10 minutes later | Same as homework |
| Results ready | 10 minutes after publication. Marks are never in the email | The parent may not view marks, or the results were withdrawn |
| Announcement | At once or at a chosen time, to the whole school or chosen classes and sections | It was cancelled |

Rules for every email:

- The parent needs a verified address and permission to receive notifications, and must not have turned that type off. The school switch for that type must be on.
- The worker reads the record again just before sending and drops anything out of date.
- Unique keys stop duplicates. A family with several children gets an announcement once.
- Quiet hours, a school daily limit, and the bounce and complaint block apply.
- Staff actions are in the audit log.

Where to find it:

- Administrators: Communications, then "Announcements, exams, results and settings". Principals: Communication. Both have tabs for sent emails with retry, settings, and editable templates with preview.
- Fee schedules page: confirm real due dates, correct one student's fee, and refund or reverse a payment.
- Teachers can edit homework. Parents choose their emails on a new preferences page.
- API: `/api/v1/admin/communications/...` and `/api/v1/parent/email-preferences`.

Main code: `backend/app/services/school_emails.py`, `email_templates.py` and `fee_payment_reversal.py`; `backend/app/api/v1/admin/school_communications.py` and `communication_settings.py`; `frontend/src/components/communications/`. Database: migration 024.

Payments: a repeated transaction reference on the same fee is refused with a 409, so one payment cannot be recorded twice. A refund or reversal is a separate record, and the payment row never changes.

## Production preparation (Phase 3)

- Worker: runs apart from the API, finishes the current email on shutdown, recovers interrupted work, keeps one failing school or step from stopping the others, and stays within the SES quota and send rate. A systemd unit is in `backend/scripts/webkoder-ses-worker.service`.
- Checks: `python -m app.cli.email_go_live_check` lists what blocks sending. `python -m app.workers.ses_dispatch --health` is for health checks.
- Monitoring: worker metrics and six more alarms in the provisioning command, nine in total. They are not created yet.
- Senders: the worker checks verified domains every day and the others every hour. Schools without a domain can use a WebKoder subdomain when `SES_MANAGED_DOMAIN` is set.
- Database: the preflight now also finds missing base tables, and the runner can undo the latest migration with `--revert`.
- Guides: [operations runbook](docs/notifications/email-operations-runbook.md), [school sender DNS guide](docs/notifications/school-sender-dns-guide.md) and [draft AWS request](docs/notifications/ses-production-access-response.md).

## Component 03 SES

- 03A–03C: SES v2 adapter, per-school tenant and domain registration (migration 022), and outbox dispatch with sender readiness checks.
- 03D: SNS signature v2 verification, `ses_event_receipts` (migration 023), event reconciliation, webhook `POST /api/v1/providers/ses/events` and SQS intake.
- 03E: live worker `python -m app.workers.ses_dispatch`, From display names, HTML bodies, live DNS ownership checks, the `/communications/email-senders` admin page, and release of stale uncertain sends after 6 hours with proof that events were arriving.
- The direct `POST /email-verification/challenges` endpoint queues through the outbox when `SES_ENABLED=1`. It never sends inside the request.
- Dependencies: `cryptography==51.0.1` and `dnspython==2.9.2`.

### Sending safeguards

Real email needs all of these at once:

1. `SES_LIVE_SENDING=1`. It is `0` now. Only the dispatch worker builds the SES adapter, and it is the only code path that calls `SendEmail`.
2. `SES_DISPATCH_SCHOOLS` lists the school. It is empty now. The school's own two activation switches must also be on.
3. In production, 02E routing (`DATABASE_PRINCIPAL_ROUTING=1`).
4. Each pass, the SES account check: expected account, sending enabled, production access (or `SES_ALLOW_SANDBOX=1` for verified test recipients), and unused 24-hour quota. A pass never claims more messages than the remaining quota.
5. Per message: a verified sender (SES identity, DKIM, ownership TXT, tenant association, tenant enabled) and no suppression, rechecked just before the send.

With live sending off, the outbox only runs against a marked disposable simulation database.

### Failure handling

- Throttling and account-level SES errors (`SendingPausedException`, `AccountSuspendedException`, `AccessDeniedException`, `NotFoundException`, `MailFromDomainNotVerifiedException`) are retried later. The school's pass stops after the first one, so the rest of the batch stays queued. SES returned a definite rejection, so a retry cannot duplicate a send.
- `MessageRejected` and `BadRequestException` fail the message. A lost response is held as unknown and never resent.
- Permanent bounces and complaints suppress the address for that school and cancel its reminders. Transient bounces mark the attempt failed. Events are deduplicated by SNS message ID and matched to one school through `ses_event_resolve_attempt`, then checked against the stored sender, recipient and configuration set.
- The SES account suppression list (bounce, complaint) is also on in the configuration set.

## AWS

- This repository is public. Resource names, the login profile and the support case number are kept out of it. Ask the owner for them.
- In place, and matching `backend/.env` when checked on 23 December 2026:
  - a configuration set with TLS required, reputation metrics, and suppression for bounces and complaints
  - an SNS topic (signature v2) that receives the delivery events and feeds an encrypted SQS queue with a dead-letter queue
  - an IAM user for the app
- The sending domain is verified in SES with DKIM.
- No SES tenants exist yet. They are created when a school registers a sender.
- Not yet created: CloudWatch alarms. Run with approval from `backend/`: `python -m app.cli.provision_ses_infrastructure --profile <profile> --region <region> --account <id> --alarms [--alarm-email <address>]`. It adds nine alarms, listed in the operations runbook, and lets the app user publish worker metrics. Everything it touches is idempotent.

### SES production access

- Checked again on 29 December 2026: `ProductionAccessEnabled` is false and the review status is still `DENIED`. The support case shows Resolved in Support Center, which means closed, not approved.
- Quota: 200 messages per 24 hours, 1 per second, verified recipients only. Sending enabled, enforcement `HEALTHY`.
- The case reply can only be read in the console. The Support API needs a paid support plan. A new request is drafted in [ses-production-access-response.md](docs/notifications/ses-production-access-response.md). It needs AWS's reason, the expected volume and the owner's details.
- Once approved, the worker detects it on its next pass. No code change is needed.

## Database

- `backend/.env` points to `127.0.0.1:5433/sms_db`. That database does not exist on this machine.
- Intended target (per `backend/.env.example`): Supabase. Runtime role `sms_app_runtime` through the transaction pooler (6543). Migration role `sms_migrator` through the session pooler (5432).
- The engines turn off asyncpg prepared statement caching on a transaction pooler (`DATABASE_TRANSACTION_POOLER=auto` detects Supabase 6543).
- Migrations 022 and 023 need 010, 013 and 018 first. The runner applies pending migrations in order. `sms_migrator` must own the public tables, and `sms_app_runtime` must exist so the grants apply.
- Read-only check before migrating: `python -m app.cli.migration_preflight` from `backend/`.
- Migration 024 (school communications) needs 013 and the base tables. It only adds tables and columns. It has run only on disposable test databases. `start_prod.sh` applies it on the next API start.
- With 02E routing, run `configure_database_principals --enable-policies` again after 024 and add the new grants. The steps are in the operations runbook.
- Applied on the target: unknown. Not applied by any agent.

## DNS

- `_dmarc.webkoder.in` (GoDaddy) still has two DMARC records, so receivers ignore both. Delete `v=DMARC1; p=none;` and keep `v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=mailto:dmarc_rua@onsecureserver.net;`. SES DKIM for `webkoder.in` is aligned, so SES mail passes.
- Each school publishes one ownership TXT (`_webkoder-ses.<domain>`) and three DKIM CNAME records shown on its sender page before its sender is ready.

## Security

- No `.env` file or credential is tracked or in Git history (all commits scanned 27 December 2026). `.gitignore` covers `.env`, keys, `.aws/` and `.claude/settings.local.json`.
- The repository sits inside a OneDrive-redirected Desktop folder. Keep it out of cloud sync, or move it, so `backend/.env` is never uploaded.
- Routed (02E) school and worker sessions set the school context, so sender registration works under `DATABASE_PRINCIPAL_ROUTING=1`. School logins need `EXECUTE` on `ses_identity_claim_conflicts(text)`.

## Changes after `8f2ec31`

- `backend/app/api/v1/super_admin/tenants.py`: in-app school onboarding failed with a 500 on databases without the old `schools` columns (`board`, `city`, `address`, `phone`, `email`, `affiliation_no`). It now writes only the columns that exist, and sets `effective_from` on the admission number format.
- `backend/app/api/v1/principal/timetable.py`: the section timetable failed in any school with no bell schedule. It now creates the default one.
- `backend/app/services/student_lifecycle.py`: `GET /students/{id}` failed for any student with a guardian.
- `backend/app/api/v1/teacher/routes.py`: `POST /teacher/homework` failed because its audit entry had no homework ID. Not retested since the fix. The teacher screen uses `/teacher/assignments`, which works.
- `backend/app/db/session.py`: every API session now commits before the reply is sent. Before this, the next request could miss a record that was just created, and a failed save still returned success. New `backend/tests/test_session_commit_order.py`.
- New `backend/tests/test_tenant_onboarding_schema.py`: onboarding with and without the old columns.
- New `backend/tests/test_new_school_first_use.py`: the first timetable view and student details.
- New `backend/tests/conftest.py`: tests no longer pick up `TRUST_CLOUDFLARE`, `SES_ENABLED` and `SES_LIVE_SENDING` from a developer's `backend/.env`.
- `super_admin/backend/tests/test_erp_sync_schools_schema.py`: the fake session was missing `scalar`, so two tests failed.
- The `next-env.d.ts` files change on every Next.js build. Leave them out of commits.

## Parent logins

- Where: the admin Students page. Open a student, then "Parents & Portal Logins". Actions: create login, reset password, remove access, add another parent.
- The login ID is an email or a phone number. The password is shown once and must be changed at first sign-in. No email is sent, so the school hands it over.
- One parent account covers all of the parent's children in a school. Removing access to the last child closes the account.
- API: `POST /api/v1/students/{id}/parent-logins`, `POST .../{relationship_id}/reset-password` and `DELETE .../{relationship_id}`, for principals and admins. Code in `backend/app/services/parent_login.py`, tests in `backend/tests/test_parent_login.py`. No migration is needed.
- Fixed on the way, because no parent could sign in before:
  - The attendance, homework, syllabus and fees pages crashed for every parent.
  - The family fee view returned a 500.
  - A saved child from another account caused a sign-in loop.
  - A fee record with no breakdown was split into three invented terms with fixed dates, which showed false overdue notices to parents and students. Both now see the real amount and due date. Test: `backend/tests/test_fee_ledger_without_breakdown.py` (no database needed).
  - The admission form dropped the guardian's phone number. It now saves the phone and email.

## Verification

### Phase 2 and Phase 3 (29 December 2026)

Run on a disposable PostgreSQL 17 with a fake SES client. No email was sent.

- New `backend/tests/test_school_emails.py`: 14 passed. It covers migration 024 (apply, undo, apply again, and refusal once it holds data), every email type, duplicates, refunds, parent preferences, templates, daily limit, quiet hours, retry, separation of two schools, and a live worker pass. The worker ran with only the grants in `WORKER_ROLE_SQL_TEMPLATE`.
- The 20 existing test files that use a database: 119 passed, 1 skipped (it needs a Redis broker).
- Seven test files without a database: 89 passed. One needed a school ID added to its fake fee record.
- The TypeScript type check passed, and the API paths used by the new screens exist.
- Screens in headless Chrome, with a demo school and all five roles: every tab of School communication, the due date, single-student fee and refund forms, homework edit and post, parent preferences, and refunded receipts for parent and student. The tabs and preferences also fit a phone screen. Emails went to a fake SES client.
- The browser check found one bug: saving an edited exam schedule always failed. It is fixed and was checked again.
- It also found an older one: after a parent switched to another child, the open page kept the first child's data until it was reloaded. Fixed in `frontend/src/app/(parent)/parent/layout.tsx`, and checked in the browser on all eight child pages with Next.js 16.4.6.
- Frontend build: `next build` passes on Next.js 16.4.6, and the built app starts. On 16.4.4 it stopped with an error because of 7 moderate security advisories. The browser check ran on 16.4.4, before the upgrade.
- Not tested: the worker with per-school logins (02E), registering a WebKoder-managed address (only the form and its refusal while SES is off), the systemd unit, and real AWS or DNS.

### Earlier work (28 December 2026)

- Locally tested without a database: SES adapter, error mapping, pass halting, account and quota gate, alarm definitions and pooler options (57 tests).
- Locally tested on disposable PostgreSQL 17, 28 December 2026: migrations 001–023 through the real runner with a separate migration role, 02E principals, runtime role security, outbox dispatch including the account-pause case, sender management and SES events (53 tests passed).
- `migration_preflight` run against a reachable empty PostgreSQL 17: it reported pending migrations and flagged a shared superuser role and a missing `sms_app_runtime`.
- Verified against real AWS (read-only): account state, quota, identities, configuration set, event destination, SNS, SQS, IAM and `.env` match.
- Verified against the target database: nothing. It is not reachable.
- Whole project on the laptop, with test databases and email off:
  - full backend suite, rerun after the parent login and fee fixes: 281 passed, 2 skipped. The skipped tests need a dedicated Redis broker and a disposable restore.
  - super admin backend: 9 passed. Both web apps build.
  - live check of all four servers: 25 of 25
  - 136 readable API endpoints returned 200 across all six roles, with no server errors
- Parent logins: 3 end-to-end API tests passed. In a real browser: create login, sign in, forced password change, remove access and add by phone all worked, and all 8 parent pages opened. The student fee fix was tested through its API code and a type check, not in a browser.
- Not tested: the older screens of the other roles in a real browser, file storage, push notifications, online payments and real email.

## Known gaps

- Opening the fee list creates a fee record for every student who has none. Without a fee structure it invents ₹50,000, and it always sets the due date to 31 December 2026. Parents see these records in the portal. Reminder emails skip them until an administrator confirms the date.
- Refunds and reversals cover the full payment only. WebKoder records them and does not move money.
- The two school activation switches (`email_enabled` and `auto_external_dispatch_enabled`) have no screen. They belong to Phase 1.
- Parents see announcements only by email, and exam schedules are not in the parent portal.
- Parents can see marks in the portal before results are published. Publishing controls only the email.
- Emails link to the preferences page, but there is no one-click unsubscribe. No screen lifts the block on an address that bounced or complained.
- Parent logins are created one at a time. There is no bulk creation, and the panel is only on the admin Students page.
- The parent fee API still returns a Section 80C figure that is a fixed 75% of any payment. The parent page no longer shows it.
- A new database cannot be built from the migrations alone. Migration 001 needs existing tables, and none creates `cashier_sessions` or `pos_cash_transactions`.
- `backend/app/services/admission_number.py` leaves out `effective_from`. It fails only for a school with no number format, on a database where that column has no default.

## Production activation steps

The exact commands are in the [operations runbook](docs/notifications/email-operations-runbook.md).

1. AWS account owner: read AWS's reply, complete the [draft request](docs/notifications/ses-production-access-response.md) and send it. Confirm `ProductionAccessEnabled` is true.
2. Domain owner: fix the DMARC record.
3. Database owner: provide the target `DATABASE_URL` and `MIGRATION_DATABASE_URL` through the deployment secret store. Back up, then run `python -m app.cli.migration_preflight` until it passes.
4. With approval, run `python -m app.db.run_migrations` against the target.
5. Complete 02E staging, create the per-school logins and their grants, and set `DATABASE_PRINCIPAL_ROUTING=1`.
6. With approval, create the CloudWatch alarms. This needs a new AWS sign-in.
7. Deploy the API over HTTPS, and the worker as its own service with `SES_LIVE_SENDING=0`.
8. For the first school: verified sender, email settings, confirmed fee due dates and the two activation switches.
9. Run `python -m app.cli.email_go_live_check` until it prints "Ready for go-live". With explicit authorization, set `SES_LIVE_SENDING=1` for that one school.
