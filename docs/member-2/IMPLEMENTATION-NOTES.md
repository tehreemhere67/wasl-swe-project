# Member 2 — Implementation notes (Modules 2 and 8)

**Module 2 — administrator verification side:** A-02 `/admin/verifications` (Member 1 baseline;
Member 2 extended the queue)
**Module 8 — basic administrator functionality:** A-03 `/admin/accounts`, A-04 `/admin/campaigns`

**APIs:** `POST /api/admin/verify` (baseline, Member 1) · `POST /api/admin/accounts/status` ·
`POST /api/admin/campaigns/decision`
**Requirements touched:** FR-VER-02, FR-VER-04, FR-VER-05, FR-VER-06 · FR-ADM-01, FR-ADM-02,
FR-ADM-03 (partial), FR-ADM-05 (partial), FR-ADM-09 (partial) · FR-CAM-02 · DR-04 ·
NFR-SEC-04, NFR-SEC-05 · NFR-LOC-01, NFR-LOC-03
**Tests and evidence:** [`tests/member-2/`](../../tests/member-2/README.md) — 32 unit tests and
16 manual cases; screenshots `07`, `08`, `09` in [`docs/screenshots/`](../screenshots/).

Member 2's Sprint 1 delivery is the administrator's working area. Organization registration
(2.1/2.2), the verification lifecycle baseline and the applicant status screen are Member 1's;
Member 2 extended the verification queue (A-02) and built the two Module 8 screens — account
management (A-03) and campaign review (A-04). A-01 and A-05…A-08 are Sprint 2 and remain
wireframe placeholders (section 12).

## 1. Where the code lives

| Piece | File | Purpose |
| --- | --- | --- |
| Rules (pure) | `src/lib/admin/rules.ts` | Account search normalization, account action validation, self/last-admin protection, campaign decision validation, status mapping, badge tone |
| Verification queue | `src/app/admin/verifications/page.tsx` | A-02: pending/all tabs, search, type filter, waiting time, details + documents + history, decision panel |
| Account management | `src/app/admin/accounts/page.tsx` | A-03: search, account/organization rows, status badges, per-row actions |
| Account action panel | `src/components/forms/admin-account-actions.tsx` | Client control for Deactivate / Reactivate |
| Campaign review | `src/app/admin/campaigns/page.tsx` | A-04: Pending Approval queue, campaign details, review panel |
| Campaign review panel | `src/components/forms/campaign-review-panel.tsx` | Client control for Approve / Reject + reason / Return for changes |
| API routes | `src/app/api/admin/accounts/status/route.ts`, `src/app/api/admin/campaigns/decision/route.ts`, `src/app/api/admin/verify/route.ts` | See [`API.md`](API.md) |
| Text | `src/lib/i18n/parts/admin.ts` (Member 2) and the `adminVerify.*` keys in `src/lib/i18n/parts/auth.ts` (Member 1) | English + Urdu, identical keys/placeholders |
| Database | Migration `003_campaigns` in `src/lib/db/migrations.ts` | New `campaigns` table — see [`DATA-MODEL.md`](DATA-MODEL.md) |
| Audit | `src/lib/audit.ts` | `organization_*`, `account_deactivated` / `account_reactivated`, `campaign_approved` / `campaign_rejected` / `campaign_returned` |
| Demo data | `scripts/seed.ts` (`ensureCampaign`) | One Pending Approval campaign for A-04; the pending/rejected organizations for A-02 are Member 1's seed |
| Tests | `tests/member-2/` | `admin.test.ts` (32), `MANUAL-TEST-CASES.md` (16), `TEST-RESULTS.md`, `results/` |

The decisions (which status change is allowed, which campaign state may be reviewed) live in
`src/lib/admin/rules.ts`. That file imports nothing — no database, no React, no `server-only` —
so plain `node` can unit-test it.

## 2. Dependencies

* **Member 1's foundation (used, not edited):** `requireAdmin`, sessions, the same-origin check,
  the database adapter, `recordAudit`, `createNotification`, PKT formatting (`formatDate`,
  `formatDateTime`, `waitingTimeParts`), the design system, the dictionary machinery, the A-02
  baseline and `/api/admin/verify`, and the DR-04 document endpoint.
* **Member 4 (campaigns):** organizers create and submit campaigns (O-01/O-02). A-04 reviews them.
  Member 2 introduced the `campaigns` table in `003_campaigns`; Member 4's migration
  `007_donor_campaign_m4` extends the same table and owns the organizer/donor screens. After an
  approval, the admin decision route calls Member 4's `notifyDonorsOfApproval` (FR-CAM-06).
* **Member 3 (inventory):** the Sprint 2 consolidated dashboard (A-01, Module 15) will read
  Member 3's inventory tables; no Sprint 1 administrator inventory screen was built.
* **Who depends on Member 2:** Member 4's approval effects hang off
  `/api/admin/campaigns/decision` (it calls Member 4's `notifyDonorsOfApproval` after an approve);
  nothing else imports Member 2's code.

## 3. Rules (one place, no copies)

**Account search** (`normalizeQuery`, `matchesAccountQuery`)

* Trim, lower-case and collapse whitespace; an empty query matches every account.
* Searches the account name, email, phone and organization name.
* Phone search is format-insensitive: `+923001110003`, `03001110003` and `3001110003` all find the
  same account. The browser page performs the same normalization in SQL over the last 10 digits.
* Search values are passed to SQL as bound parameters (`$1`), never concatenated into the query.
  The page builds a `contains` pattern from the trimmed text; the pure helper treats regex
  metacharacters literally.

**Account status changes** (`validateAccountAction`, `canChangeAccountStatus`)

* Only `deactivate` and `reactivate` are accepted; a user id is required.
* An administrator cannot change their **own** account (`403`, `self`).
* The **last active administrator** cannot be deactivated (`409`, `last_admin`).
* Repeating the current state is refused (`409`, `already_deactivated` / `already_active`).
* Deactivation updates `users.status` and deletes every session for that user, so the account is
  signed out immediately and refused at login and on its next request.

**Campaign decisions** (`validateCampaignDecision`, `campaignStatusFor`,
`isReviewableCampaignStatus`)

* Decisions are `approve` → `approved`, `reject` → `rejected`, `return` → `draft`
  ("return for changes").
* A reason of at least 3 characters is required to reject or return; approval needs no reason.
* Only a campaign in `pending_approval` may be reviewed; anything else is `409 not_pending`.
* The six SRS 4.2 statuses are unchanged: `draft`, `pending_approval`, `approved`, `rejected`,
  `cancelled`, `completed`.
* `campaignStatusTone` maps a status to the shared badge tones so the label looks the same
  everywhere (IR-02).

## 4. A-02 — verification queue (`/admin/verifications`)

Baseline delivered by Member 1: Pending queue with waiting time and document count, details and
supporting documents, full decision history, Approve / Reject + reason / Suspend / Reinstate, and
the `?tab=all` / `?org=<id>` states.

Member 2's extension:

* **Text search** (`?q=`): organization name, licence number, representative name and official
  e-mail.
* **Organization-type filter** (`?type=hospital|blood_bank|donation_org`), with an **All types**
  default.
* The active tab, search text and type filter are preserved when switching tabs or selecting a
  different organization, so the reviewer does not lose their place.
* The search form is a normal GET form: it works without JavaScript and the filtered queue can be
  bookmarked.

Decisions still go through Member 1's `POST /api/admin/verify`: status + `verification_history` +
audit in one transaction, then `notifyOrganizationDecision` (in-platform notification and SMS).
A rejection or suspension requires a reason; approval and reinstatement do not.

## 5. A-03 — account management (`/admin/accounts`)

* **Search** by name, e-mail, phone or organization name (`?q=`), with **All / Organizations /
  Donors** tabs (`?type=`). The count shows the total matches; the list is capped at 100 rows.
* **Phone search accepts the local Pakistani form.** `0300…` is normalized to the last ten digits
  before matching, so an administrator can type the number the organization gave them.
* Each row shows the account name, role, Active/Deactivated status, e-mail or phone, organization
  name, the organization's verification badge (FR-VER-05) and the join date.
* **Deactivate** sets `users.status = 'deactivated'` and deletes the account's sessions.
  **Reactivate** restores `active`. Both go through one JSON endpoint (section 7 and `API.md`).
* The administrator's own row is marked and has no button; the API also refuses it. The last active
  administrator cannot be deactivated.
* Every change is audited as `account_deactivated` or `account_reactivated` with the previous and
  new status, the target role and the actor.
* A deactivated account is refused at login and by `getSession()`, so an already signed-in session
  stops working on its next request.

## 6. A-04 — campaign review (`/admin/campaigns`)

* The queue lists **Pending Approval** campaigns only, oldest first, with the organizer and the
  waiting time; the queue is capped at 100.
* The details panel shows the title and description in the administrator's current language
  (English or Urdu), the organizer with its **Verified** badge, start/end in PKT, venue, area,
  target blood groups, the description and the campaign status badge.
* **Approve** makes the campaign visible to donors, records the decision and notifies the
  organizer. Member 4's `notifyDonorsOfApproval` then announces it to donors who match the
  campaign (FR-CAM-06).
* **Reject + reason** stores the reason and notifies the organizer.
* **Return for change** stores the reason and sends the campaign back to **Draft**; the organizer
  can edit and resubmit it.
* Only a Pending Approval campaign can be reviewed; a second attempt returns
  `409 not_pending`, and a notification failure never undoes a recorded decision.
* Decisions are audited as `campaign_approved`, `campaign_rejected` or `campaign_returned`.

## 7. Access control

* The administrator layout (`src/app/admin/layout.tsx`) calls `requireAdmin()`; every page also
  calls it for defence in depth.
* Route handlers do not run the layout, so each API re-checks: same-origin → session → role
  `admin`. A wrong role gets `403`; an anonymous request gets `401`; a wrong-origin write gets
  `403`.
* There is no public administrator registration. The only administrator is created by the seed
  script (Member 1).
* The administrator has no inventory write routes: Module 8.5 ("must not arbitrarily modify another
  blood bank's inventory") is satisfied by there being no such endpoint.

## 8. Wireframe match

* **A-02:** Pending registrations with waiting time, a selected organization's details, its
  documents, its decision history and the Approve / Reject / Suspend / Reinstate controls. The
  Member 2 additions (search box, type filter) sit in the page header and do not move the wireframe
  structure.
* **A-03:** "Accounts", the search field, the "Donor/org · Status" row and the Deactivate /
  Reactivate actions. Role, organization and verification badges were added because the SRS and
  FR-VER-05 require them.
* **A-04:** "Pending campaigns", the campaign details block and the Approve / Reject + reason /
  Return for change actions. The campaign status badge and waiting time were added for the same
  reason.

Both languages are complete: every new label is in `src/lib/i18n/parts/admin.ts` in English and
Urdu, and the pages use logical Tailwind classes so the Urdu layout mirrors (NFR-LOC-03).

## 9. Data and migrations

`003_campaigns` adds the `campaigns` table used by A-04. It is additive and was coordinated with
Member 4, who later extended it in `007_donor_campaign_m4`. `users`, `organizations`,
`organization_documents`, `verification_history`, `audit_log`, `notifications` and `settings` are
read as they are. Full column list, constraints and indexes: [`DATA-MODEL.md`](DATA-MODEL.md).

## 10. Audit and notifications

| Action | Written by | Entity |
| --- | --- | --- |
| `organization_approved` / `rejected` / `suspended` / `reinstated` | `/api/admin/verify` (A-02) | organization |
| `account_deactivated` / `account_reactivated` | `/api/admin/accounts/status` (A-03) | user |
| `campaign_approved` / `campaign_rejected` / `campaign_returned` | `/api/admin/campaigns/decision` (A-04) | campaign |

* A-02 decisions use `notifyOrganizationDecision`: an in-platform notification in both languages
  plus an SMS to the organization's official phone (Dev Outbox when no provider is configured).
* A-04 decisions write a bilingual in-platform notification for every active user of the organizer
  organization, linked to `/organizer/campaigns`. On approval, Member 4's donor notification runs
  afterwards.
* The audit entries are written; the A-06 viewer is Sprint 2, so the administrator reads them
  through the database until then (FR-ADM-05 is partial for that reason).

## 11. Tests and evidence

| Activity | Command | Result |
| --- | --- | --- |
| Member 2 unit tests | `node tests/member-2/admin.test.ts` | **32 / 32 pass** |
| Whole suite | `pnpm test` | **370 / 370 pass** across 13 files (Member 2's 32 included) |
| Manual cases | [`MANUAL-TEST-CASES.md`](../../tests/member-2/MANUAL-TEST-CASES.md) | **16 / 16 pass** |
| Type check / build | `pnpm typecheck`, `pnpm build` | clean |

The 32 unit tests cover account search and normalization, account-action validation, the
self/last-admin rules, campaign decision validation, status mapping, reviewable states and the
type guards. The database-backed flows were verified manually against the running app; the evidence
and reproduction steps are in [`tests/member-2/TEST-RESULTS.md`](../../tests/member-2/TEST-RESULTS.md).

## 12. Sprint 2 and known limits

Reserved for Sprint 2 (still wireframe placeholders):

* **A-01** `/admin` — consolidated inventory dashboard (Module 15), reads Member 3's inventory.
* **A-05** `/admin/flags` — flag queue and content hiding (Module 16).
* **A-06** `/admin/audit` — audit-log viewer (Module 16).
* **A-07** `/admin/reports` — request and donation-activity reports (Module 16).
* **A-08** `/admin/settings` — administrator-maintained settings and Karachi areas (Module 16).

Consequently FR-ADM-04 is not delivered, and FR-ADM-03, FR-ADM-05 and FR-ADM-09 are partial; the
current status is recorded in [`docs/TRACEABILITY.md`](../TRACEABILITY.md).

Known limits of the delivered Sprint 1 screens:

* Account and campaign lists are capped at 100 rows; the account count still shows the full total.
* Search is a *contains* search. `0300` matches every account whose number starts `0300` (all the
  seeded demo accounts), which is expected; type more digits or the full number to narrow it.
* There are no bulk actions; accounts are changed one row at a time.
* The audit log has data but no viewer until A-06.
* There is no separate administrator inventory screen in Sprint 1; the consolidated inventory
  visibility required by 8.3 is delivered by the Sprint 2 A-01 dashboard, which reads Member 3's
  inventory tables.

## 13. How to verify

```powershell
pnpm db:seed      # pending + rejected organizations (A-02), one pending campaign (A-04)
pnpm test         # 370 tests; Member 2's 32 included
pnpm dev          # http://localhost:3000, administrator: admin@wasl.pk / WaslAdmin#2026
```

Then:

1. `/admin/verifications` — pending/all tabs; search `Jinnah`, type `Hospital`; open the document;
   reject with a reason, then approve another registration.
2. `/admin/accounts` — search `Ali`, `Aga`, then `03009876543`; deactivate the donor and check that
   its login is refused; reactivate it. Check that your own row has no button.
3. `/admin/campaigns` — open the seeded campaign; reject with an empty reason (refused), then with
   a reason; re-seed (`pnpm db:reset` + `pnpm db:seed`) to test Return and Approve.
4. Switch to اردو and repeat one check on each screen; the layout must mirror.

The exact API payloads and status codes are in [`API.md`](API.md); the end-user steps are in
[`USER-MANUAL-ADMIN.md`](USER-MANUAL-ADMIN.md).
