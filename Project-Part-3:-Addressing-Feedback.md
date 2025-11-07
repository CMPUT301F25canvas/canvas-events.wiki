### Feedback from Oct 26, 2025
Hi team, 
I started evaluating part 2 but it is not completely marked yet.  I do have some suggestions to help you improve your UI.

> Registration is  not a requirement, you don't need a UI for that either.
 - We removed the Sign up/Log in screen and replaced it with the profile page. Users can add their name, email, and address to this page.

> Your US 01.07.01 screens indicate that a user has to have a profile before anything else. That's not correct. They should be able to browse the app.
-  - We removed the Sign up/Log in screen and replaced it with the profile page. Users can add their name, email, and address to this page.

> US 01.06.01 should show a QR code scanning option that allows users to scan existing QR codes (say on event posters). Add US 01.06.02 is not labeled. It's kind of present but unlabeled.
- We have a button on our Home page that will eventually open a QR code scanner. This is not yet implemented

> Missing UI for US 02.02.01 (list waiting list entrants) and US 02.05.02 (send notification to those who won), US 03.07.01 (delete organizers). US 02.06.04 is not done. It is labeled but that screen does not fulfill the req.
- We have a screen that shows waiting list entrants, cancelled entrants, enrolled entrants. The button changes which category of entrants are shown.

> Did you miss  01.05.01, US 01.05.02, US 01.05.03, US 01.05.04 and US 01.05.05?
- We added labels to our screens. We now have a mock_up page that labels these screens

> Why did you label US 02.01.01 with a bunch of US numbers (US 02.01.01, 02.01.04, 02.02.03, 02.03.01, 02.04.01) You can at most add 02.02.03 (geolocation) and 02.01.04 (registration period) to it.
- Asked for clarification and mentioned that these can be added to the Event Creation form

> Correct the label for US 03.03.01 US 03.08.01


Some suggestions to improve your UI
> US 02.06.01 to US 02.06.04 i.e. displaying a list can be done through filters. requirement.
- Will take this into account. Waitlist entrants are stored in the database with a "status" field. Will make filtering easier

> US 02.07.01 to US US 02.07.03 should show a send notification button. You're showing a list of entrants who were notified.
- 

> You don't need a huge back button on some random screens. Have a back arrow on all pages.
- Add the back button only to screens that make sense.


### Feedback from Oct 28, 2025
This feedback is for team canvas's project part 2 submission. Please know that the project is not graded yet. Let me know if you have any questions or concerns in today's meeting.  Also please know that I have not read your response to my previous email. 

Apparently, some risk values you have assigned to the user stories are not correct??
Why is US 03.07.01 a High risk?
- We went over the Product Backlog and re-evaluated the risk levels and user story points. Had one person be the main decision maker for consistency 

Be a bit specific in acceptance criteria. For example for issue #47
"If an invite is rejected, there must be a way to redraw a replacement" should be The organizer is able to manually select an entrant or initiate an automatic "Draw Replacement" action  

For #41 you could have an acceptance criteria like below:
1. When the app scans a QR code it links to the correct event.
2. The event details show the event details such as name, location.
Fix typos in #42

US 01.07.01 or issue #43 has a description in the title. You cannot use login and registration at all. It's not an 'IF'.s
- Removed login and registration from the application

The user story points are not carefully estimated. USP are an estimate of the effort you anticipate to put in to finish a story. How does updating profile (US 01.02.01) have a USP estimate of 5 while scanning QR code to link details (US 01.06.01) has an estimate of 1. Clearly, the latter is difficult.
- We went over the Product Backlog and re-evaluated the risk levels and user story points

Also how is it low risk? Isn't this one of the core functionalities of the to allow people to find events and signup? If they cannot do it, they will delete the app. How is this low risk? I see 01.01.03 is a high risk which is very similar.

01.05.01 should probably be a medium risk.
02.07.03 should also be high risk (same as 02.07.02)

Half-way user stories: 25 of 46 user stories selected, not sure if its half the user story points.

Adding notifications is an ambitious goal. You may exclude US 01.06.01 since you're doing one US that involves QR code.
- Removed notification related stories from the halfway checkpoint.

I don't think you should do Admin related for now. These are just my thoughts. Do what works best for you guys. Make sure to update the half-way checkpoint labels this week if you plan to drop some user stories.
- We decided to move forward with the Admin-related tasks for now while working on the other User Stories

--- UI mockups & storyboards:
Missing mockups. Storyboard present. Labeled storyboard. Weel
> Registration is  not a requirement, you don't need UI for that either.

> Your US 01.07.01 screens indicate that a user has to have a profile before anything else. That's not a correct assumption. They should be able to browse the app.

> US 01.06.01 should show a QR code scanning option that allows users to scan existing QR codes (say on event posters). Add US 01.06.02 is not labeled. It's kind of present but unlabeled.

> 03.08.01 should show a complete notification. I don't know why you're listing events

> Missing UI for US 02.02.01 (list waiting list entrants) and US 02.05.02 (send notification to those who won), US 03.07.01 (delete organizers). US 02.06.04 is not done. It is labeled but that screen does not fulfill the req.
> Did you miss  01.05.01, US 01.05.02, US 01.05.03, US 01.05.04 and US 01.05.05?

> Why did you label US 02.01.01 with a bunch of US numbers (US 02.01.01, 02.01.04, 02.02.03, 02.03.01, 02.04.01)
You can at most add 02.02.03 (geolocation) and 02.01.04 (registration period) to it
> Correct the label for US 03.03.01 US 03.08.01

Suggestions to improve
> US 02.06.01 to US 02.06.04 i.e. 'displaying a list' can be done using filters. .

> US 02.07.01 to US US 02.07.03 should show a send notification button. You're showing a list of entrants who were notified.
> You don't need a huge back button on some random screens. Have a back arrow on all pages.

--- CRC cards:
Many useful classes are identified.
I'm not sure if EventSettings should be a separate class. CSVFile either.
EntrantProfile can be just a profile so it can serve all users including admin and organizers.
EventManager could potentially do both: browsing and filtering.
Do you need a WaitingList? WaitingListManager is fine.

--- Suggestions: 
> Going forward, you can break down the task into smaller parts by creating sub-issues under the same issue. This will help you stay focused, improve communication, and make it easier to track progress. I will not ask you to write acceptance criteria, or user story points for the sub-issues so it's not extra work.
> On the repository homepage, can each student kindly add their Name and github username?
> Please also consider adding a brief description of your project under the project name .
> For UI, ensure smooth navigation to the home page and proper behavior for the back button.
