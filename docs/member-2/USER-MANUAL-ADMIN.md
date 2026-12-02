# Wasl User Manual — Administrator

**For:** the Wasl platform administrator.
**Covers:** verifying organizations (A-02), managing accounts (A-03) and reviewing campaigns (A-04).
The other administrator menus (inventory dashboard, flags, reports, audit viewer, settings) are
Sprint 2 and are labelled as placeholders in the app.

---

## 1. Signing in

1. Open the Wasl website and sign in with the administrator account
   (`admin@wasl.pk` in the demo — there is no public administrator registration).
2. You land in the **Administration** area. The menu underneath the header is:
   **Inventory · Reports · Verify organizations · Campaign review · Flags + hide content ·
   Accounts · Audit log · Settings + areas**.
3. The top bar has the language switch (English / اردو), the notification bell and your profile
   menu (with **Log out**).

Only **Verify organizations**, **Campaign review** and **Accounts** are working in Sprint 1. The
others open a page that names the Sprint 2 module that will build them.

---

## 2. Verify organizations (`/admin/verifications`)

Use this screen to review a new hospital, blood bank or donation organization and to suspend or
reinstate an existing one.

### Find a registration
1. Open **Verify organizations**.
2. Use the **Pending** tab for registrations waiting for a decision, or **All** to see every
   organization and its current status.
3. Type in the search box (organization name, licence number, representative or official e-mail)
   and/or choose an **Organization type**, then press **Search**. Empty the search and choose
   **All types** to restore the full list.

### Read the details
Select an organization in the queue. The right-hand panel shows:

* address, official phone, official e-mail, licence number and representative;
* the supporting document(s) with their size — press one to open it (only the administrator and
  the submitting organization may open it);
* the **History** of every decision with the administrator's name, date, time and reason;
* how long the registration has been waiting and how many documents it attached.

### Make a decision
The buttons depend on the current status:

| Current status | Buttons | What happens |
| --- | --- | --- |
| **Pending** | **Approve** | Status becomes **Verified**; the organization can use its operational screens. |
| **Pending** | **Reject + reason** | Status becomes **Rejected**. A reason is required and is shown to the applicant. |
| **Verified** | **Suspend** | Status becomes **Suspended**; the organization immediately loses operational access. A reason is required. |
| **Suspended** | **Reinstate** | Status returns to **Verified** and access is restored. |
| **Rejected** | — | The organization can re-apply from its own status screen; it then returns to Pending. |

A rejection or a suspension without a reason is refused with a message under the buttons. Every
decision is stored in the history and the applicant is notified in the platform (and by SMS to the
official phone when the messaging provider is configured). The message at the bottom reminds you
that the applicant sees the new status after logging in.

---

## 3. Accounts (`/admin/accounts`)

Use this screen to deactivate an account that must be blocked, and to reactivate it later.

### Find an account
1. Open **Accounts**.
2. Choose **All**, **Organizations** or **Donors**.
3. Type a name, e-mail, phone or organization name and press **Search**.
   The phone search accepts the number with or without the country code (`0300…` and
   `+92300…` both work). The line above the list shows how many accounts match.

Each row shows the account name, its role, **Active** or **Deactivated**, the e-mail or phone, the
organization and its verification badge, and the join date. Your own account is marked
"This is your own account".

### Deactivate or reactivate
Press **Deactivate** on an active account or **Reactivate** on a deactivated one. The list refreshes
and the status badge changes.

* **Deactivate** signs the person out immediately and refuses their next login. Their sessions are
  deleted, so a browser that was already signed in stops working on the next page.
* **Reactivate** restores the account and the person can log in again.
* You **cannot deactivate your own account** (the button is replaced by a note, and the server
  refuses it as well).
* You **cannot deactivate the last active administrator** — the platform always keeps one working
  administrator login.
* Deactivating an already deactivated account, or reactivating an active one, is refused.
* Every change is written to the audit log with you as the actor.

---

## 4. Campaign review (`/admin/campaigns`)

Use this screen to review the blood drives that verified organizers have submitted.

1. Open **Campaign review**. The queue lists campaigns in **Pending approval**, oldest first, with
   the organizer and how long it has been waiting.
2. Select a campaign. The details show the title and description in your current language, the
   organizer with its **Verified** badge, the start and end (Karachi time), venue, area, target
   blood groups and the campaign status.
3. Choose one action:

| Button | Result |
| --- | --- |
| **Approve** | The campaign becomes **Approved**; the organizer is notified, donors can see it, and matching donors may receive a campaign notice. |
| **Reject + reason** | The campaign becomes **Rejected**. A reason is required and is sent to the organizer. |
| **Return for change** | The campaign goes back to **Draft** with your reason, so the organizer can edit and resubmit it. |

A rejection or return with an empty (or shorter than 3 characters) reason is refused with a message
under the buttons. Only a campaign that is still **Pending approval** can be reviewed; if it was
already handled, the page shows "This campaign has already been reviewed." and no change is made.

A notification failure never cancels a decision — the decision is saved and the audit entry is
written first.

---

## 5. Language and layout

The language switch in the header changes the whole application between English and Urdu. Urdu is
right-to-left and the layout mirrors; your choice is remembered after signing in again. The demo
screens work at phone width (360 px) without horizontal scrolling.

---

## 6. What is not available yet

| Menu | Screen | Status |
| --- | --- | --- |
| **Inventory** | A-01 consolidated inventory dashboard | Sprint 2 placeholder |
| **Flags + hide content** | A-05 flag queue and content hiding | Sprint 2 placeholder |
| **Audit log** | A-06 viewer of the recorded audit entries | Sprint 2 placeholder |
| **Reports** | A-07 request and donation-activity reports | Sprint 2 placeholder |
| **Settings + areas** | A-08 editor for distances, weights, thresholds and Karachi areas | Sprint 2 placeholder |

The audit **data** is already being written (including every verification, account and campaign
decision), but until A-06 is built it can only be read from the database.

---

## 7. Problems and common questions

| Message / situation | Meaning and what to do |
| --- | --- |
| "No registrations are waiting." | Nothing is Pending. Open the **All** tab to see verified/rejected/suspended organizations. |
| "No campaign is waiting for review." | No campaign is in Pending approval; the organizer must submit one first. |
| "This campaign has already been reviewed." | Another administrator (or an earlier click) already decided it; nothing was changed. |
| "You cannot deactivate your own account." | Self-deactivation is blocked so you cannot lock yourself out. Ask another administrator. |
| "The last active administrator cannot be deactivated." | Create or reactivate a second administrator first. |
| A deactivated user says they cannot log in. | Expected. Press **Reactivate** on their row; they can log in again. |
| A document link says forbidden. | Only the administrator and the organization that uploaded the document may open it. |
| Searching `0300` returns many accounts. | Phone search is a *contains* search; all demo numbers begin `0300`. Type more digits or the full number. |
| A menu opens a page that says "Sprint 2". | That administrator feature is not built yet; it is listed in section 6. |

---

## 8. Quick verification checklist

1. Open a Pending registration, search for it by name, reject it with a reason, then approve it and
   check the history shows both decisions.
2. Search an account by its local phone number, deactivate it, try to log in with it (refused), then
   reactivate it.
3. Open the campaign in Pending approval and try **Reject + reason** with an empty reason (refused),
   then with a reason (accepted). Reset the demo data to test **Return for change** and **Approve**
   again.
4. Switch to اردو and repeat one check on each screen; the layout must mirror.

Demo data is restored with:

```powershell
pnpm db:reset
pnpm db:seed
```
