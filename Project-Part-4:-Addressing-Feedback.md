Feedback from our TA Hareem was compiled from in-person comments and the Project Part 3 feedback on the Canvas submission. Below will show specific comments and how we addressed that feedback in this submission:

> "You do not have to follow your UI mockups 100%. Improve your UI where possible instead of sticking to the mockups"
- Many of our UI screens, especially the UI related to Organizer User Stories, were modified to be more consistent with the other UI screens.
- We updated our Mock-ups on the GitHub Wiki page to fit our new UI screens.

> "Your app lacks intuitiveness at certain places"
- We adjusted our UI to make creating an event easier.

> "Add some details to your event. Images can really change the look and feel of the app. Use those in poster and if possible display events along with the poster on the main page"
- We changed the listing of events from a list view to a card view. This is more aesthetically pleasing versus our old solution.
- We also included more details in the event listing


> "Issues: missing event details such as time location start date. Add shall add start and end date to the events, time, locations"
- Added these details to the event creation form and to the event detail UI screens

> "Event creation complete except QR code generation. Image poster not done? Some implementation done"
- In the previous submission, the QR code and Image upload were finished but not tested or implemented into the application.
- These were tested by checking both the firebase storage and the application.
- The QR code was both generated, and tested. The QR code redirects users to the linked event, as specified in US 01.06.01

> "You can join waitlist but not cannot do anything beyond that so far"
- The join waitlist was updated to consider the entrant limit and geolocation requirement as well
- The implementation of the notification user stories allowed for functionality after joining the waitlist to be completed
    - i.e) accepting/declining invite, organizers viewing a waitlist, organizers running the lottery

> "You can't view the waitlisted entrants for now"
- The waitlist has been implemented and can be filtered by the status of the entrant (waiting, accepted, declined, cancelled)

> "Search/filter just place holders"
- Searching has been implemented. It works for searching by name, keyword, and location
- Filtering was implemented. Events can be filtered by date and category

> "Notifications are not implemented yet"
- All notification user stories were developed and tested

> "The event after creation does not update the event. bug. but open when you reopen the app"
- We fixed the issue with caching the database at the beginning. The event list will now update after an event has been created

> "Backlog: whatever is in review in backlog shall be reviewed and moved to completed"
- The group emphasized using the GitHub backlog more in Project Part 4. When user stories were completed, they were moved to the correct part of the backlog.

> "Sprint Planning/meeting notes: Not everyone added to the meeting notes what they have completed and what they plan to do."
- The group spent time discussing plans for the week during the Lab meetings and our own scheduled meetings. This prevented people from working on the same user stories, which was an issue in earlier stages of the project.

> "Comprehensive connectivity to the server but occasionally the UI does not update until the app refreshes."
- The app was refactored to acomodate to auto updates to the UI

