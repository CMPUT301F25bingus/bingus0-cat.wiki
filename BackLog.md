# Sprint Plan — Next Weekly Meeting

**Dates:** <Oct. 21st > → <Oct. 28th>  

## Scope (Committed Stories for this sprint)
We each take **1–2 small stories** that minimize dependencies. Larger stories stay for later.

- **Basma(Event/QR/Poster)**
  -  

- **Ipsa (WaitingList)**
  -  

- **Raahim (LotteryService)**
  - 

- **Sara (Invitation/Registration)**
  - #16 — US 01.05.02 Accept invitation - 3 Story Points
  - #17 — US 01.05.03 Decline invitation - 3 Story Points

- **Maansi (NotificationService)**
  -  

- **Zach (Profile/Admin Profiles)**
  - 

---

## Definition of Done (DoD)
- Feature works on device/emulator with Firestore.
- Public model/service methods have **Javadoc**.
- Each file has a header comment (purpose + TODOs).
- Tests:
  - Unit tests for service/model logic.
  - Espresso test where UI is added.
- Code passes lint/format; PR approved; merged to main branch.

---

## Acceptance Criteria (per story)
- **#16 Accept invitation**
  - Given an entrant with a pending invitation, when they tap “Accept”, then `registrations/{entrantId}` is created with `status=active` and invitation becomes `accepted`.

- **#17 Decline invitation**
  - Given an entrant with a pending invitation, when they tap “Decline”, then invitation becomes `declined`.

---

## Meeting Agenda (next week)
1. 3-min per owner: demo current story(ies)/give details on what is done.
2. Decide next 1–2 stories each for the following week.
3. Risks/blockers; actions.
