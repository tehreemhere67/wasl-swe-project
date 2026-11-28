# Wasl — Sprint 2 traceability (in progress)

Maps the Sprint 2 requirements worked on so far (Modules 14 and 17) to implementation, documentation
and evidence. Sprint 1 traceability remains in [`TRACEABILITY.md`](TRACEABILITY.md).

**Status:** Module 14 foundation implemented; Module 17 documentation updated, implementation pending
cards 17.3–17.6. Last verified: 28 November 2026.

## Module 14 — request-related notification workflows (Member 1)

| Requirement | Implementation | Tests / evidence | Status |
| --- | --- | --- | --- |
| **FR-NOT-04** — every notification stored in the in-platform centre | `src/lib/notifications/request-service.ts` (`deliver` always writes the notification row); `src/lib/notifications.ts` (`createNotification`) | Unit tests for content; notification centre page reads the rows | Foundation implemented; event triggers pending Module 10 |
| **FR-NOT-05 / FR-NOT-06** — SMS / WhatsApp where feasible | `externalChannels()` in `src/lib/notifications/request-events.ts`; `sendSms` adapter; WhatsApp has no provider yet (`notification_deliveries` records `failed` with `whatsapp_not_configured`) | Channel-policy unit tests | Foundation implemented |
| **FR-NOT-07** — channel policy by urgency (A-24) | `externalChannels()`: Critical/Urgent SMS + WhatsApp where enabled; Planned produces no donor match; banks only when the bank enabled SMS; hospital in-platform | Channel-policy unit tests | Foundation implemented |
| **FR-NOT-08** — request notification content | Bilingual templates in `buildRequestNotification()` with group, component, hospital + verified badge, urgency, needed-by, delivery date (when present), area, link; no patient information | Content unit tests + no-patient assertions | Foundation implemented |
| **FR-NOT-09** — edited / closed notices | `notifyRequestChanged()` service function | Unit tests for updated/closed content | Foundation implemented; trigger from Module 10 pending |
| **FR-NOT-10** — delivery status, retry, dedupe | `notification_deliveries` table (migration `009_request_notifications`); `dedupeKeyFor()`; `shouldRetryDelivery()` 3×/5 min; `retryFailedRequestDeliveries()` | Dedupe and retry unit tests | Foundation implemented |
| **FR-NOT-11** — escalation support | Transport/dedupe hooks documented for Module 13's escalation sweep (`docs/member-1/MODULE-14-NOTIFICATIONS.md`) | Policy tests; live escalation pending Module 13 | Partially covered (transport only) |
| **FR-NOT-02** — response / offer notices to hospital | `notifyHospitalOfResponse()`, `notifyHospitalOfOffer()` | Content tests | Foundation implemented; triggers pending Modules 12/13 |
| **FR-NOT-01 / FR-DON-12** — privacy | Willing response reveals donor contact; declined/withdrawn do not | Response-content unit tests | Foundation implemented |

Module 14 integration contract: [`member-1/MODULE-14-NOTIFICATIONS.md`](member-1/MODULE-14-NOTIFICATIONS.md).

## Module 17 — delivery date (Member 1)

| Requirement | Change | Documentation | Test / code status |
| --- | --- | --- | --- |
| **FR-REQ-10** (new) | Delivery date required on a request; date-only; today or later; not after needed-by; editable while Open/Partially Fulfilled; shown on H-04/H-05 and to banks/donors; informational only | **SRS v1.2** (`docs/source/Wasl-SRS-v1.2.pdf`), change log in [`SRS-AMENDMENTS.md`](SRS-AMENDMENTS.md) | Pending cards 17.3–17.6 |
| FR-REQ-01 | Field list + validation amended | SRS v1.2 §3.1 | Pending 17.3/17.6 |
| FR-REQ-08 | Delivery date editable with other fields | SRS v1.2 §3.2 | Pending 17.3/17.4/17.6 |
| FR-NOT-08 | Request notifications include delivery date | SRS v1.2 §3.3; Module 14 templates already accept `deliveryDate` | Template support implemented; end-to-end pending Module 10 |
| UC-04 | Main flow step 1 includes delivery date | SRS v1.2 §3.4 | Documented |
| DR-01 | Delivery-date integrity rule | SRS v1.2 §3.5 | Pending 17.3/17.6 |
| §4.1 / §4.2 | Request information row + status note | SRS v1.2 §3.6/§3.7 | Documented |
| Wireframes | H-03/H-04/H-05/H-06 revised | [`Wasl-Wireframes-Sprint2-Amendment.pdf`](source/Wasl-Wireframes-Sprint2-Amendment.pdf); [`WIREFRAMES.md`](WIREFRAMES.md) | Documented |
| Manual tests | Delivery-date cases | [`tests/member-1/SPRINT-2-MANUAL-TEST-CASES.md`](../tests/member-1/SPRINT-2-MANUAL-TEST-CASES.md) | Documentation cases pass; UI/API cases pending |

## Verification snapshot

| Check | Result (28 Nov 2026) |
| --- | --- |
| Unit suite | 370 / 370 pass (25 new Module 14 tests) |
| TypeScript | `tsc --noEmit` clean |
| Production build | compiled successfully |
| Migration | `009_request_notifications` applied; `request_id`, `dedupe_key`, `notification_deliveries` present |
