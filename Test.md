# **EventMaster Storyboard & UI Flow**

> A comprehensive visual storyboard illustrating the entrant, organizer, and admin user flows for the EventMaster application.

## 1. Main User Interface Diagram
<p align="center">
  <img src="https://github.com/user-attachments/assets/9873259a-a214-400d-b91f-eb8dd1e2269c" alt="EventMaster Storyboard" width="100%">
</p>
Figure 1: Main user interface layout and storyboard sequence. Arrows indicate transitions triggered by user actions.

## 2. Storyboard Description 
### **Entrant Flow**

| Screen / Action | Description | Related User Stories |
|------------------|--------------|-----------------------|
| **Scan QR Code** | Entrant scans event QR code to open event detail page. | US 01.06.01 |
| **Event Details Page** | Displays event info, poster, organizer, time, and registration deadline. | US 01.06.02, US 01.05.04 |
| **Join Waiting List** | Entrant clicks *Join* to register interest in the event. | US 01.01.01 |
| **Leave Waiting List** | Entrant opts to leave an event waiting list. | US 01.01.02 |
| **Lottery Notification** | Entrant receives app notification of selection or rejection. | US 01.04.01 – US 01.04.02 |
| **Accept / Decline Invitation** | Entrant accepts or declines participation when selected. | US 01.05.02, US 01.05.03 |
| **Profile Page** | Shows entrant info and event participation history. | US 01.02.01 – US 01.02.03 |
| **Device Identification** | Entrant automatically recognized by device. | US 01.07.01 |

---

### **Organizer Flow**

| Screen / Action | Description | Related User Stories |
|------------------|--------------|-----------------------|
| **Organizer Dashboard** | Main landing page for event management. | US 02.01.01, US 02.01.04 |
| **Create Event Form** | Organizer inputs event info, capacity, and registration dates. | US 02.01.01, US 02.01.04, US 02.03.01 |
| **Poster Upload** | Upload or update event promotional image. | US 02.04.01 – US 02.04.02 |
| **QR Code Generation** | App generates a QR code linking to the event. | US 02.01.01 |
| **Entrant Management Page** | View and manage waiting list participants. | US 02.02.01, US 02.02.03 |
| **Geolocation Map View** | Optional visualization of entrant locations. | US 02.02.02, US 02.02.03 |
| **Lottery Draw / Sampling** | Organizer triggers random draw for selection. | US 02.05.02, US 02.05.03 |
| **Notifications Panel** | Send notifications to chosen or waiting entrants. | US 02.05.01, US 02.07.01 – US 02.07.03 |
| **Export Results** | Export final entrant list (CSV). | US 02.06.05 |

---

### **Admin Flow**

| Screen / Action | Description | Related User Stories |
|------------------|--------------|-----------------------|
| **Admin Dashboard** | Admin home screen for system monitoring. | US 03.04.01, US 03.05.01 |
| **Event Management View** | Browse and remove events. | US 03.01.01 |
| **Profile Management View** | Browse or delete entrant/organizer profiles. | US 03.02.01, US 03.07.01 |
| **Image Browser** | Review and delete uploaded images. | US 03.03.01, US 03.06.01 |
| **Notification Logs** | View notification history. | US 03.08.01 |

