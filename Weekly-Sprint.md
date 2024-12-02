**Weekly Sprint**
(Oct 15 - Oct 18)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   |  create home page, dashboard for user, organizer and admin, and relevant placeholder screens                                   |   finished that | done with home screen and placeholders         |
| Sankalpa| Complete 1-2 AdminDashboards User Stories |   Addressed feedback for project part 2 regarding CRC cards                             |          |
| Brandon |To create organizer event creation screen|                                    |          |
| Meesha  | To create user profiles for entrants|                                    |          |
| Aditi   | To create layout for joining/unjoining wait list | XML files for Joining and unjoining waitlist                   |          |
| Nikita  |    Begin the organizer events, and the list associate with them, ie the user list for a waiting list for a certain event                                 |                                    |          |

**Weekly Sprint**
(Oct 21 - Oct 25)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   | Create facility deletion feature for admin, start planning for accept/decline/no response feature for notifications sent from organizer to user for joining an event                                  |  created facility deletion feature - long press delete | plan to change from long-press to custom list view item with a delete button         |
| Sankalpa| Create the three screens for Admin manage events, manage images, manage profiles     | Added functionality for upload picture (02.04.01, 02.04.02). Added input validation for creating event input fields                                   |          |
| Brandon |Create Event Activity, and Create facility profile |                             |          |
| Meesha  | Create user profile layout                               | QR code Scanner for user events (layout + functionality), finished US 01.06.01 and US 01.06.02. Also created user profile layout.                             |          |
| Aditi   | Create waitlist functionality for user (joining and unjoining the waitlist) | almost done US 01.01.02 and started UML                                   |          |
| Nikita  |   touch up the waitinglist and begin creating manage events                                  |                   created a user list and classes associated with them. including XMLs, same for the waiting list                 |          |

**Weekly Sprint**
(Oct 28 - Nov 1)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   | Finish the response feature for  user to respond to an invite to join message by organizer, and also the auto-profile picture creation feature for the user profile (also make necessary changes ro storyboard and annotate all arrows, plus nake transitions more clean)                                   | delegated tasks, start redesigning the nav bar based on TA comments                                   |          |
| Sankalpa|  Finish creating admin specific list of all events, images, and profiles (US 03.01.01, US 03.03.01)   |  Remove events and browse events                                  |          |
| Brandon |  US 02.02.01, US 02.03.01, Add update button. Add ability to manage profile after creation  |  CreateEventActivity, CreateFacilityProfile      |          |
| Meesha  | Finish functionality for user profile, including uploading user profile picture and information                                |                            |          |
| Aditi   | Finish screens for notification screen for user, and update storyboard |started notification activity and UML                                    |          |
| Nikita  |          Finish manage event list and finish the waiting list buttons, including sampling                           |             Debugging and helping others write their code just so I can begin my part                        |        |


**Weekly Sprint**
(Nov 4 - Nov 8)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   |  Fix QR code scanner, fix event sign  up feature, fix all connections between the screens and bottom navigation menu, finish javadocs                           |  Finished fixing QR scanner for full functionality along with Nikita's help, fixed User Profile auto image generation in case they remove or didn't upload a profile picture, made it so that event sign up with QR code checks any limit on waiting list before allowing sign up, redirect an unregistered user to the User Profile creation screen upon opening the app, help in connecting the navigation bar to all the screens, complete notification settings activity and fix layout for notification list and make the reload button functional, merged all our code together with Nikita's help, fix admin manage facilities, made the UI consistent, delegate tasks to group members, added toasts for edge cases of Remove Image button in User Profile | I need to work on my JUnit tests, and fixing the reload button so it doesn't bypass the notifications disabled setting, improve manage facilities so the View button can show the Facility image as well, also need to fix Delete Picture button on Facility Profile|
| Sankalpa|  US 03.03.01, US 03.06.01, help with UML diagrams and javadocs    |    US 03.01.01, US 03.04.01, US 03.05.01, US 03.02.01                           |         |
| Brandon | User docs, testing, save event poster to refer back to | JavaDocs for all activities, US 02.01.01, US 02.01.03,  US 02.03.01, US 02.04.01      |          |
| Meesha  | user sign up for event functionality                                 |   QR code scanner which takes you to event details, javadoc comments, test cases, UML, storyboard and mockup                        |           |
| Aditi   |Finish the user notification functionality and finish the UML, user docs and testing | ViewEventActivity, ViewEventsJoined, UnJoinEvents, EventsJoinedActivity, EventsJoinedAdapater, Storyboard, User Mockup and UML                                 |          |
| Nikita  |           finish the sampling and notifications              |           helped fix qr code infinite scan, created notifcations and their responses and sending notifications, adjusted the manage event list and its buttons, you can delete and view and much more, created sampling and its functions, created selected and cancelled list, integrated all of that with the firebase database, created final list and implemented transitions, adjusted buttons. created Junit tests, helped debug, created managewaitlist. helped with mergin the code with adnan. TLDR: Most of the organizer and more than half the notifications including sending and responding to them and its functions concerning event and lists, viewing list, navigation across, notifications, for more go read project user stories, or check the updated story board for event and notification parts. Helped debug gradle issues.                   |     All I wish to finish is the admin manageevents, but otherwise mostly done, but I am struggling with the Junit test   |

**Weekly Sprint**
(Nov 18 - Nov 22)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   | find bugs and update new issues in Project BackLog and add missing user stories | updated new issues and missing user stories |         |
| Sankalpa| Add admin verification check and manage events (image of events) as well   | UML, CRC cards, admin manage profiles, images (profiles)                    |        |
| Brandon |Add ability to save event poster activity as an image, CreateEventActivity UI and back button fixes|      Javadocs HTML generation and bug fixes      |          |
| Meesha  |delete notifications button |bug fixes, home screen greeting, back button, remove facility profile image                                      |         |
| Aditi   |Implement unjoin feature and work on remaining issues  | unjoin feature, bug fixes, Improvement/UI issues               |          |
| Nikita  |Plan to start addressing issues in manage events and other slight things, and begin writing Junit|            comepleted custom notifications and the autonotifications                        |          |

**Weekly Sprint**
(Nov 25 - Nov 29)

| Name    | Plan to do                          | What's Finished                    | Review   |
|---------|-------------------------------------|------------------------------------|----------|
| Adnan   | fix user profile remove image button, change random-pic upload to auto-pic generation for user profile, complete geo-location user stories, help with Unit tests | fixed remove image button in user profile, completed auto-pic generation, fixed QR scanner bugs, fix admin manage profile images bug, added additional features to Manage Events waitlist and Result List activities, did 3 JUnit tests, and did more bug fixes |         |
| Sankalpa| Update UML, CRC cards addressing feedback from part 3. Assist with UI clean up for consistency across all screens   |                   All Admin User Stories as well as Admin Privilege feature. Added Home button in navigation bar as well as added functional and consistent back button across several screens. |   |
| Brandon |   JUnit, ManageEvent edit button bug fix|Ability to save EventPoster as an image. Update qrHash for event. Back button bug fixes for EventPoster and CreateEvent, Check for text input before allowing for event creation, fix save event poster |          |
| Meesha  |update home screen for a more personalized experience (currently pretty blank(, more bug fixes, assist with updating storyboard and mockup  | delete notifications bug fix                                   |          |
| Aditi   |update UML, storyboard, and mockup |Unjoin feature, reload notifications button visibility |          |
| Nikita  |junit and changing the username to actual name and fixing deleting user from waitlist  |          finished the junit, show name instead of device id, deletion from selected list, adnan did waiting list, and as well as fixed notification deletion                          |          |