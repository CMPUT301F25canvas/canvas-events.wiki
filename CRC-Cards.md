### Event

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Contains event data, such as the date, description, poster, QR Code | Users |
| Contains Organizer names | Organizer |
| Contains the names of Users in draw. | Administrators |
| | Image |

---

### EventBrowser

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays all events open for waiting lists | Event |
|  | DatabaseHandler |
|  | UIHandler |

---

### EventFilter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Filters events by user-selected criteria | EventBrowser |
| Filters events by user-selected criteria | Event |
| Filters events by user-selected criteria | UIHandler |

---

### WaitingListManager

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manages join/leave logic for waiting lists | Event |
|  | EntrantProfile |
|  | DatabaseHandler |
|  | UIHandler |

---

### WaitingList

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Ordered entrants per event | NotificationService |
| Keeps track of the count of entrants |  |
| Sampling support |  |

---

### EventWaitingList

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Holds information about the entrant location | Map |
|  | EventSettings |

---

### EntrantProfile

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Stores entrant's personal info and ID reference | ProfileManager |
|  | WaitingListManager |
|  | EventHistoryManager |

---

### Entrant

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Manage invitations (view/accept/decline) | Invitation |
| Manage notification preferences | Preferences |
| Sign up from Event Details. | NotificationService |
|  | RegistrationService, Event, WaitingList |
|  | Event |
|  | WaitingList |

---

### ProfileManager

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Handles signup, login, update, and delete | EntrantProfile |
|  | DatabaseHandler |
|  | UIHandler |

---

### ChosenEntrantAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all chosen participants should be displayed | EntrantArray |
| Interacts with NotificationService to send a notification to everyone in this list | NotificationService |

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
|  |  Export |

---

### WaitingListAdapter

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Custom ListView of how all entrants on the waiting list should be displayed. | WaitingList |

---

### EntrantArray

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Stores the names and userID of chosen, canceled, and enrolled participants in appropriate arrays | ChosenEntrantAdapter |
| Interacts with NotificationService to send a notification to new entrants added. “Notified” appended to entrants who have been informed. | CanceledEntrantAdapter |
| “Notified” appended to entrants who have been informed. | FinalEntrantAdapter |
| | Entrant |
| | NotificationService |

---

### CanceledEntrant

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Checks if the event deadline has passed. If the deadline has passed, it should cancel entrants who didn’t enroll and add them to the canceled entrants array. | EntrantArray |
| | CanceledEntrantAdapter |

---

### CSVFile

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Simple class that exports the list of all enrolled entrants in a CSV file | EntrantArray |
| The organizer can export the file by clicking a button visible only in the FinalEntrantAdapter ListView | FinalEntrantAdapter |
| Show a simple toast message after successful export |  |

---

### Invitation

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Status lifecycle PENDING → ACCEPTED \| DECLINED \| EXPIRED | Entrant |
| Contains a deadline | Event |
| Links entrant and event; emits domain events | NotificationService |
| Emits domain events | LotteryEngine |
|  | RegistrationService |

---

### LotteryEngine

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Sample entrants | WaitingList |
| Create invitations | Invitation |
| Send notifications | NotificationService |
| Replacement draw on decline/expiry. | Event |
|  | AuditLog |

---

### RegistrationService

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Validate window/capacity | Event |
| Convert ACCEPTED → REGISTERED | Invitation |
| Update counters | Entrant |
| Persist registration | AuditLog |

---

### NotificationService

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Push + in-app to chosen, canceled, waitlisted, and enrolled entrants | Entrant |
| Respect Preferences | Preferences |
| Persist items for Notification Center | Invitation |
|  | Event |
|  | AuditLog |
|  | EntrantArray |

---

### Preferences

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Per-category toggles (organizer/marketing) | Entrant |
| Report effective delivery mode | NotificationService |
| Critical always on (in-app) |  |

---

### AuditLog

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Record lottery/invitation/registration/notification actions; simple query for review. | LotteryEngine, Invitation, RegistrationService, NotificationService |
| Record lottery/invitation/registration/notification actions; simple query for review. | LotteryEngine, Invitation, RegistrationService, NotificationService |
| Record lottery/invitation/registration/notification actions; simple query for review. | LotteryEngine, Invitation, RegistrationService, NotificationService |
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




