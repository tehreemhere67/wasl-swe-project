# Member 2 — Sprint 2 test results

**Modules:** 15 (consolidated administrator inventory) and 16 (reports and oversight)
**Date:** 2 December 2026
**Environment:** Windows · Node 24 · pnpm · Next.js 15.5 · PostgreSQL 16 (PGlite)

## Summary

| Activity | Command | Result |
| --- | --- | --- |
| Unit suite | `node tests/run-all.ts` / `pnpm test` | **408 / 408 pass**, 0 fail, 18 test files |
| Member 2 pure tests | auto-discovered from `tests/member-2/` | Sprint 1's 32 + five Sprint 2 files |
| TypeScript | `pnpm typecheck` | clean |
| Production build | `pnpm build` | compiled successfully; 59 pages; all new admin/API routes present |
| Migration + seed | `pnpm db:seed` | `010_admin_oversight` applied; two banks have batches; demo flags created |
| Live pages | production server, admin session | `/admin`, `/admin/banks/[id]`, `/admin/flags`, `/admin/audit`, `/admin/reports` (3 tabs), `/admin/settings`, A-02/A-03/A-04 → **200**, no error page |
| Live APIs | production server, admin/donor sessions | settings save 200; invalid settings 400; flag create 200; duplicate 409; dismiss 200; fake ids 404; non-admin 403; request flag 409 |

## New unit-test files

| File | Covers |
| --- | --- |
| `tests/member-2/inventory.test.ts` | Aggregation by group/component and bank, expiring windows, low stock, empty/ordering |
| `tests/member-2/settings.test.ts` | Ranges, weights total, areas (empty/duplicate/coordinates), compatibility matrix, expiry windows |
| `tests/member-2/flags.test.ts` | Flag validation, hide/dismiss rules, entity/action guards, label keys |
| `tests/member-2/audit.test.ts` | Filter normalization, paging links, action labels |
| `tests/member-2/reports.test.ts` | PKT today, default/custom/reversed ranges, tab validation |

## Live checks performed

* Admin login; `/admin` contained **Consolidated inventory**, **Waiting for you** and links to two
  bank drill-downs; bank page rendered read-only.
* `/admin/audit` returned rows; `?action=settings_updated` contained the settings audit row.
* `/admin/reports?tab=donations|inventory` rendered aggregates; `?tab=requests` rendered the
  Module 10 guard message (no crash).
* `/admin/settings` rendered the form; posting the current settings JSON returned `200`; an empty
  payload returned `400` with field errors.
* Donor created a flag on a campaign (`200`), duplicate would be `409`, admin queue showed it, admin
  dismissed it (`200`), the queue no longer contained it, and the audit log showed
  `flag_created`/`flag_dismissed`.
* Admin hid a seeded campaign flag with a reason (`200`): the campaign became `cancelled`, the flag
  became `hidden`, the organizer received a **Campaign cancelled** notification, and `content_hidden`
  appeared in the audit log. The demo database was then reset and reseeded so the submitted demo is
  clean.
* Donor `/admin` → 307; donor admin APIs → 403; fake flag/campaign ids → 404; request flag → 409.
* Server stopped after verification; no temporary payloads left in the repository.

## Not yet exercised end to end

* Request report data and request hiding — **now exercised** after Member 5's Module 10 added the
  `requests` table: see `scripts/verify-requests.mjs` §7 and `tests/member-5/SPRINT-2-RESULTS.md`
  (A-07 request tab, request flag, duplicate 409, dismiss, hide -> cancelled, hospital notified).
* Donor-response figures — blocked on Member 4's Module 13.
* Actual SMS delivery (Dev Outbox only).
