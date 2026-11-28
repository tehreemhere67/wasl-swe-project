# Member 1 — Sprint 2 manual test cases (Module 17: delivery date)

Cases for the new delivery-date requirement (Module 17). The **documentation cases** (SRS, wireframes,
traceability) are complete; the **implementation cases** are pending cards 17.3–17.6 and will be
executed once Module 10's request form (H-03) is merged.

**Owner:** Member 1 · **Requirement:** FR-REQ-10 (plus FR-REQ-01, FR-REQ-08, FR-NOT-08, UC-04, DR-01)
**SRS:** [`docs/source/Wasl-SRS-v1.2.pdf`](../../docs/source/Wasl-SRS-v1.2.pdf) ·
**Wireframes:** [`docs/source/Wasl-Wireframes-Sprint2-Amendment.pdf`](../../docs/source/Wasl-Wireframes-Sprint2-Amendment.pdf)

## How to execute (when Module 10 is merged)

```powershell
cd wasl
pnpm db:seed
pnpm dev
```

Log in as `hospital@demo.wasl` / `WaslDemo#2026` and open `/hospital/requests/new` (H-03).
For the notification checks, log in as a matched donor and open the notification centre.

## Cases

| ID | Requirement | Steps / scenario | Expected result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| **TC-M1-S2-17-001** | FR-REQ-10 | Open SRS v1.2 and check the new requirement and amended FR-REQ-01/08, FR-NOT-08, UC-04, DR-01, §4.1/§4.2. | All amendments present with a change log; v1.2 PDF opens. | **Pass** | `docs/source/Wasl-SRS-v1.2.pdf`; `docs/SRS-AMENDMENTS.md` |
| **TC-M1-S2-17-002** | FR-REQ-10 | Open the revised wireframe sheets for H-03/H-04/H-05/H-06. | Delivery date is shown after needed-by on H-03/H-06, in the H-04 summary and on H-05; validation note present. | **Pass** | `docs/source/Wasl-Wireframes-Sprint2-Amendment.pdf`; `docs/WIREFRAMES.md` |
| **TC-M1-S2-17-003** | FR-REQ-10, FR-REQ-01 | Submit H-03 with every field filled except the delivery date. | Submission is refused; the delivery-date field shows a required error. | Pending (card 17.4) | — |
| **TC-M1-S2-17-004** | FR-REQ-10 | Submit H-03 with today's date as the delivery date. | Accepted; request is created. | Pending (cards 17.3/17.4) | — |
| **TC-M1-S2-17-005** | FR-REQ-10, DR-01 | Submit H-03 with yesterday's date. | Rejected with a field error; no request is created. | Pending (cards 17.3/17.6) | — |
| **TC-M1-S2-17-006** | FR-REQ-10 | Submit H-03 with a delivery date after the needed-by date. | Rejected with a field error. | Pending (cards 17.3/17.6) | — |
| **TC-M1-S2-17-007** | FR-REQ-10 | Submit H-03 with delivery date equal to the needed-by date. | Accepted; equality is allowed. | Pending (cards 17.3/17.6) | — |
| **TC-M1-S2-17-008** | FR-REQ-08 | On an Open request, open H-06 and change the delivery date; save. | Change is saved, appears in the request history, and responders are notified. | Pending (cards 17.4/17.6) | — |
| **TC-M1-S2-17-009** | FR-REQ-08, FR-REQ-02 | Open H-06 for a Fulfilled/Cancelled/Expired request. | Delivery date is read-only; editing is refused. | Pending (cards 17.4/17.6) | — |
| **TC-M1-S2-17-010** | FR-REQ-10 | Open H-04 and H-05 after creating a request. | Delivery date is displayed in the confirmation summary and request detail. | Pending (cards 17.4/17.6) | — |
| **TC-M1-S2-17-011** | FR-NOT-08 | Create a Critical/Urgent request with a delivery date; inspect the bank and donor notifications in English and Urdu. | Both notifications include the delivery date and all other required fields; no patient information. | Pending (card 17.5) | — |
| **TC-M1-S2-17-012** | FR-REQ-10 | Check `docs/TRACEABILITY-SPRINT-2.md` and the backlog Module 17 cards. | FR-REQ-10 is traced to SRS, wireframes, cards and tests. | **Pass** | `docs/TRACEABILITY-SPRINT-2.md`; `docs/SPRINT-2-BACKLOG.md` |

## Notes

- Cases 003–011 become executable when Module 10's H-03/H-05/H-06 screens and Module 17's code cards
  land; they are deliberately marked **Pending** rather than claimed as passing.
- Bank/donor display cases are added to the Module 17 cases, not duplicated in Member 3/4 files; those
  members' tests still cover their own screens.
