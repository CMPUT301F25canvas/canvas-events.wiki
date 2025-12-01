## Notes From Hareem (Demo Feedback)
- Each item in the events list can include date of event (same day events, multi-day events), location.
- Possibly make a card format for events on main page (name of event + image poster)
- Search for/filter events by keyword, event title, description, location, event time (weekends vs weekdays).
- Perhaps move the “Create Event” button from the “My Events” page to the “Home” page. Change the button to an add icon button.
- There should be a way to load a QR code/image into the camera in the Android Studio emulator so the scanning can be tested.
- Take a video of final demo as a backup (not ideal)
- Only need to demo the best features, not all user stories. 
- Critical features: notifications to entrants, admin. Implement maps for events.
- Fix bug: make sure new events created are displayed on the main page as soon as the firebase is updated.

## Progress from Last Week
- Over reading week: implemented the waitlist for events
- Over reading week: implemented QR Code generation and Event poster upload to firebase

## Group Discussion
- Meet on Thursday as a work session to get much of the project completed.
- Emily, Vijay, Faraz will work together to do all of the notification user stories.
- Lance to work on implementing the map for organizers
- Ethan to work on adding event criteria and event history.
- Gui to work on Entrant Event Detail page (poster and other details)

## Group Future Deliverables
- Notifications
- Event Map
- Fixing Caching issue
- Improvement of UI

## Individual Sprint Planning (Nov 18 to Nov 25)
What user stories and tasks do we plan to do for the next week?

### Lance
- Work on US 02.02.02 - organizer map
    - How to use the Google Maps SDK
    - How to save the location of entrants in the waiting list
- Fix the Image poster upload
    - How to store images on firebase
- Fix the QR Code upload
    - How to store the QR code on firebase
    - How to retrieve event details after scanning the QR code

### Vijay
- Work on setting up notifications. 
- Storage of notifications in firestore. 
- Sending of notifications to different entrants.
- Setup Admin view of all notifications sent to Entrants
- Change Admin's profile view. Right now, it shows user profiles as their IDs. Change it to usernames.

### Emily

### Gui
- Work on image storage and display
- Added posters to event detail page
- Worked on admin functionalities to delete posters

### Faraz

### Ethan
- Event criteria and event history

