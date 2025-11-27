**Notes From Hareem**
- Do not delete your branches after merging
    - Can convert it to inactive instead
- If we did decide to remove User Stories from the halfWay checkpoint, keep a log
- Keep a log of which User Stories were developed (Project backlog, Git commit messages, writing it down in our weekly update meetings)

**What was done last week**
- Each person connected their UI screens to one another
    - Still need to connect the UI screens of the entire application together

**Group Discussion**
- What will the profile page in our nav bar contain?
    - Personal Information
    - My created events
    - Registered Events
    - Login to Administration Role
    - Delete profile
- What are the different types of categories for the events?
    - Need to follow up with Hareem

**Future Deliverables**
- Complete all/most of the User Stories assigned in the halfwayCheckpoint
    - Have at least one test case per person, preferably one test case per class, method, function
- **Project Demo:** November 18
    - All group members **must** be there
    - Demo the app to Hareem
- Discuss any blockers
- Merge the entire project together
- Discuss what the plan is for reading week

### Sprint Planning (Nov 4 to Nov 7)
**Lance**  
- Blocker: types of categories so that I can include that in my event creation form
- Look at how to implement the QR code functionality
- Connect Event Creation form to firebase
    - Save Event object to Firebase - follow the database structure
- Connect Organizer Event List to firebase
    - Retrieve events from events collection who have the same organizerID as the current user.
- Connect Organizer section to MainActivity
- Develop test cases for Event, EventRepository, QRCodeGenerator, OrganizerEventCreationFragment, OrganizerEventListFragment

**Ethan**
- US 01.02.04: delete profile
- US 01.02.02: update info
- US 01.02.01: provide info
- Us 01.06.02: sign up