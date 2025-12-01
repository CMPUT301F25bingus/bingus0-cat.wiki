# 📑 Table of Contents
- [Home](Home)
   - Table of Contents
   - Brief App Overview
- [CRC](CRC)
   - Object-Oriented Analysis Using Class-Responsibility-Collaboration (CRC) Cards 
- [EventMaster Storyboard & UI Flow](EventMaster-Storyboard-&-UI-Flow)
   - Storyboard and UI Mock
- [Previous Meetings (Sept. 1st – Nov. 5th)](Prev.-Meetings-(Sept.-1st---Nov.-5th))
   - Summary Of work done prior
- [Sprint Plan (Nov. 18 – Nov. 25)](Sprint-plan-(Nov.-18---Nov.-25))
   - Sprint Planning
- [Sprint Plan (Nov. 25 – Dec. 2)](Sprint-plan-(Nov.-25---Dec.-2))
   - Sprint Plannig
- [UML](UML)
   - UML for the Current implementation of the Software
---
# 🎟️ EventMaster – Lottery-Based Event Registration App

EventMaster is an Android application designed to simplify event organization and participation using a **fair lottery-based system**. Instead of first-come-first-served registration, users join a waiting list and are randomly selected after the registration period ends. This ensures **equal access, fairness, and accessibility** for all users.

The app supports three main user roles:
- **Entrants** – People who sign up for events  
- **Organizers** – People who create and manage events  
- **Administrators** – People who manage the app’s content and users  

It is built using **Firebase** for real-time data storage, notifications, and synchronization.

---

## 🎯 Purpose of the App

Many community centre events fill up quickly, making it difficult for people with work, disabilities, or limited time to register fairly. EventMaster solves this problem using a **lottery system**, where users simply express interest during a registration window and are randomly selected after it closes.

This removes time pressure and promotes **accessibility, fairness, and transparency**.

---

## 🧑‍💼 How to Use – By User Type

### 👤 Entrant (Event Participant)

Entrants use the app to discover events and join waiting lists.

**Typical Workflow:**
1. Open the app and browse available events.
2. Scan a **QR code** from a poster or organizer.
3. View full event details (date, location, poster, registration deadline).
4. Join the **waiting list**.
5. Receive a notification when:
   - You are **selected** (“win” the lottery)
   - You are **not selected**
6. Accept or decline the invitation if selected.
7. View your **event history** and profile.
8. Update or delete your profile at any time.
9. Optionally disable notifications.

---

### 🧑‍🏫 Organizer (Event Creator)

Organizers use the app to create and manage events and handle the lottery process.

**Typical Workflow:**
1. Create a new event with:
   - Name, description, time, and location
   - Registration start and end dates
   - Maximum capacity
   - (Optional) Waitlist Cap
2. Upload an **event poster**.
3. Generate a unique **QR code** for promotion.
4. Monitor the **waiting list** in real time.
5. (Optional) Enable **geolocation verification**.
6. Run the **lottery draw** at the end of the registration period.
7. Send notifications to selected entrants.
8. Replace cancelled entrants by drawing new ones.
9. View:
   - Waitlisted entrants
   - Selected entrants
   - Cancelled entrants
   - Final enrolled list
10. Export the final list (Enrolled entrants) as a **CSV file**.
11. Send notifications to:
    - All waiting entrants
    - Selected entrants
    - Enrolled entrants
    - Cancelled entrants

---

### 🛡️ Admin (System Manager)

Administrators manage the integrity and safety of the platform.

**Admin Capabilities:**
- Remove events
- Remove user profiles
- Remove uploaded images
- Browse all events, profiles, and images
- Remove organizers who violate app policy
- Review logs of all notifications sent by organizers
- Approve organizer account requests

---

## ⚙️ Key Features

- ✅ Lottery-Based Event Registration  
- ✅ QR Code Event Access  
- ✅ Real-Time Firebase Integration  
- ✅ Multi-Role User System  
- ✅ Event Poster Upload  
- ✅ Push Notifications  
- ✅ Optional Geolocation Verification  
- ✅ CSV Export for Organizers  

---

## Example Scenarios

- A parent signs their child up for swimming lessons by scanning a QR code and joining a waiting list.
- An organizer posts weekly dance classes and runs a lottery after registration closes.
- An admin reviews uploaded content and removes violations.
