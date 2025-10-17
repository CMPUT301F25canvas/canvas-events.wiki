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

