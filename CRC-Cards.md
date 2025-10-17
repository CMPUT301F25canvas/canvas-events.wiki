### Event

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Contains event data – Organizer names, Users in draw. | Users, Organizer, Administrators, Image |

---

### EventBrowser

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays all events open for waiting lists | Event, DatabaseHandler, UIHandler |

---

### EventFilter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Filters events by user-selected criteria | EventBrowser, Event, UIHandler |

---

### WaitingListManager

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages join/leave logic for waiting lists | Event, EntrantProfile, DatabaseHandler, UIHandler |

---

### WaitingList

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Ordered entrants per event; count(); sampling support. | NotificationService |

---

### EventWaitingList

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Holds information about the entrant location | Map, EventSettings |

---

### EntrantProfile

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Stores entrant's personal info and ID reference | ProfileManager, WaitingListManager, EventHistoryManagerx |

---

### Entrant

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manage invitations (view/accept/decline); manage notification preferences; sign up from Event Details. | Invitation, Preferences, NotificationService, RegistrationService, Event, WaitingList |

---

### ProfileManager

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Handles signup, login, update, and delete | EntrantProfile, DatabaseHandler, UIHandler |

---

### ChosenEntrantAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all chosen participants should be displayed. Interacts with NotificationService to send a notification to everyone in this list. | EntrantArray, NotificationService |

---

### CanceledEntrantAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all canceled participants should be displayed. | EntrantArray |

---

### FinalEntrantAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all enrolled participants should be displayed. | EntrantArray, Export |

---

### WaitingListAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all entrants on the waiting list should be displayed. | WaitingList |

---

### EntrantArray

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Stores the names and userID of chosen, canceled, and enrolled participants in appropriate arrays. Interacts with NotificationService to send a notification to new entrants added. “Notified” appended to entrants who have been informed. | ChosenEntrantAdapter, CanceledEntrantAdapter, FinalEntrantAdapter, Entrant, NotificationService |

---

### CanceledEntrant

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Checks if the event deadline has passed. If the deadline has passed, it should cancel entrants who didn’t enroll and add them to the canceled entrants array. | EntrantArray, CanceledEntrantAdapter |

---

### CSVFile

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Simple class that exports the list of all enrolled entrants in a CSV file. The organizer can export the file by clicking a button visible only in the FinalEntrantAdapter ListView. Show a simple toast message after successful export. | EntrantArray, FinalEntrantAdapter |

---

### Invitation

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Status lifecycle PENDING → ACCEPTED \| DECLINED \| EXPIRED; deadline; links entrant/event; emits domain events. | Entrant, Event, NotificationService, LotteryEngine, RegistrationService |

---

### LotteryEngine

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Sample entrants; create invitations; send notifications; replacement draw on decline/expiry. | WaitingList, Invitation, NotificationService, Event, AuditLog |

---

### RegistrationService

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Validate window/capacity; convert ACCEPTED → REGISTERED; update counters; persist registration. | Event, Invitation, Entrant, AuditLog |

---

### NotificationService

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Push + in-app to chosen, canceled, waitlisted, and enrolled entrants; respect Preferences; persist items for Notification Center. | Entrant, Preferences, Invitation, Event, AuditLog, EntrantArray |

---

### Preferences

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Per-category toggles (organizer/marketing); report effective delivery mode; critical always on (in-app). | Entrant, NotificationService |

---

### AuditLog

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Record lottery/invitation/registration/notification actions; simple query for review. | LotteryEngine, Invitation, RegistrationService, NotificationService |

---

### QRCodeGenerator

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Generates the QR code for every Event. | Event |

---

### Organizer

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Create an event, edit an event, add details to an event. | Event, EventSettings |

---

### EventRegistrationForm

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Gathers information required from the user. | Entrant, EventWaitingList |

---

### Map

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays the location of entrants registered for the current event. | Entrant, Event |

---

### EventSettings

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Contains information required to create an event. Could include things like date, registration date range, entrant limit. | Event, Collaborators |




