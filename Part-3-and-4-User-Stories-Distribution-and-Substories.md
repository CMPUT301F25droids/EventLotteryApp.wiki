# User:
**US 01.01.01 As an entrant, I want to join the waiting list for a specific event (Suhayb)**
* UI Component: button to join waitlist		
* Backend: add user to waitlist of the event

**US 01.01.02 As an entrant, I want to leave the waiting list for a specific event (Suhayb)**
* UI Component: add leave waitlist button to event details page if user is in waitlist
* Backend: remove user from waitlist

**US 01.01.03 As an entrant, I want to be able to see a list of events that I can join the waiting list for. (Suhayb)**
* UI Component: home page of events showing event posters; events are clickable
* Backend: retrieve all the presently active events

**US 01.01.04 As an entrant, I want to filter events based on my interests and availability. (Suhayb)**
* UI Components: add filter buttons and options to home page
* Backend: apply selected filters to the list of events

**US 01.02.01 As an entrant, I want to provide my personal information such as name, email and optional phone number in the app (Nafee)**
* UI Component: upon sign up request user to input; on the user profile page allow user to edit
* Backend: save this is info as part of user attributes; allow updates 

**US 01.02.02 As an entrant I want to update information such as name, email and contact information on my profile (Suhayb)**
* UI Component: on the user profile page allow user to edit
* Backend: delete old information and store new information

**US 01.02.03 As an entrant, I want to have a history of events I have registered for, whether I was selected or not. (Fadil)**
* UI Component: add button for “My events” and provide a list of events joined and status on said page
* Backend: track all events user is in waitlist for and respective statuses 

**US 01.02.04 As an entrant, I want to delete my profile if I no longer wish to use the app.  (Suhayb)**
* UI Component: delete profile button on profile page
* Backed: remove user and all related information from database

**US 01.04.01 As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery) (Fadil)**
* UI Component: design notification content
* Backend: upon selection, send signal to entrant device to display notification

**US 01.04.02 As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery) (Fadil)**
* UI Component: design notification content
* Backend: upon not being selected, send signal to entrant device to display notification

**US 01.04.03 As an entrant I want to opt out of receiving notifications from organizers and admins (Farah)**
* UI Component: add opt out button on user profile page
* Backend: block all signals that would display notifications

**US 01.05.01 As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up. (Rayyan)**
* UI Component: design notification content (to inform that lottery is being re-run);
* Backend: Re-run lottery 

**US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event. (Rayyan)**
* UI Component: design button for accept
* Backend: add user to “users that are allowed to register” list if invitation accepted

**US 01.05.03 As an entrant I want to be able to decline an invitation when chosen to participate in an event. (Rayyan)**
* UI Component: design decline button
* Backend: do not add user to list of users that can register; notify organizer to re-run lottery

**US 01.05.04 As an entrant, I want to know how many total entrants are on the waiting list for an event. (Farah)**
* UI Component: add waitlist count to event details page
* Backend: getCount function for waitlist; update UI everytime count changes (i.e. someone joins/leaves)

**US 01.05.05 As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process. (Rayyan)**
* UI Component: add information area on event details page
* Backend: display the information (set by organizer)

**US 01.06.01 As an entrant I want to view event details within the app by scanning the promotional QR code. (Mashdee)**
* UI Component: add Scan QR Code button; camera UI
* Backend: access user camera; process QR code; lead user to the correct event page

**US 01.06.02 As an entrant I want to be able sign up for an event from the event details. (Mashdee)**
* UI Component: display sign up button to user once the user wins the lottery and accepts
* Backend: add user to signed up users if button clicked

**US 01.07.01 As an entrant, I want to be identified by my device, so that I don't have to use a username and password. (Suhayb)**
* UI Component: None
* Backend: track user device with user info; bypass authentication display i.e. login/signup

# Organizer:
**US 02.01.01 As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app. (Mashdee)**
* UI Component: Create event button; Generate QR Code button
* Backend: add event to the events database; generate QR code that links to event page

**US 02.01.04 As an organizer, I want to set a registration period. (Fadil)**
* UI Component: calendars to start and end date of period
* Backend: store registration information with event; disable join waitlist list button until start date and after end date for entrants

**US 02.02.01 As an organizer I want to view the list of entrants who joined my event waiting list (Nafee)**
* UI Component: add button; current waitlist page
* Backend: upon click of button, retrieve list of entrants

**US 02.02.02 As an organizer I want to see on a map where entrants joined my event waiting list from. (Rayyan)**
* UI Component: add map option; display map and locations
* Backend: retrieve locations of entrants and add to map

**US 02.02.03 As an organizer I want to enable or disable the geolocation requirement for my event. (Nafee)**
* UI Component: toggle to enable and disable
* Backend: adjust the geolocation accordingly

**US 02.03.01 As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list. (Nafee)**
* UI Component: add option to limit entrant on create event page
* Backend: disable join waitlist button for users if limit exceeds

**US 02.04.01 As an organizer I want to upload an event poster to the event details page to provide visual information to entrants. (Nafee)**
* UI Component: add button to upload poster; display files for user to select
* Backend: store poster as part of event object

**US 02.04.02 As an organizer I want to update an event poster to provide visual information to entrants. (Nafee)**
* UI Component: add option to update 
* Backend: update the stored poster for event

**US 02.05.01 As an organizer I want to send a notification to chosen entrants to sign up for events. (Fadil)**
* This is the notification that they "won" the lottery.
* UI Component: notify winner button; input for notification message
* Backend: send signal upon click to winner

**US 02.05.02 As an organizer I want to set the system to sample a specified number of attendees to register for the event. (Fadil)**
* UI Component: number input field for sample size; “Run lottery” button
* Backend: random selection algorithm that samples specified number of attendees

**US 02.05.03 As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation. (Rayyan)**
* UI Component: add “Draw Replacement” button to selected list display
* Backend: trigger system to select a new entrant from waiting list

**US 02.06.01 As an organizer I want to view a list of all chosen entrants who are invited to apply. (Mashdee)**
* UI Component: list displaying invited entrants; view winners button
* Backend: fetch and display list of selected entrants

**US 02.06.02 As an organizer I want to see a list of all the cancelled entrants. (Mashdee)**
* UI Component: separate “Cancelled Entrants” tab or section
* Backend: retrieve and display entrants with cancelled status

**US 02.06.03 As an organizer I want to see a final list of entrants who enrolled for the event. (Mashdee)**
* UI Component: list  labeled “Final Entrants”; add button to view list
* Backend: fetch finalized entrant data from backend

**US 02.06.04 As an organizer I want to cancel entrants that did not sign up for the event (Rayyan)**
* UI Component: add cancel button for selected entrants
* Backend: remove entrants from selected list

**US 02.06.05 As an organizer I want to export a final list of entrants who enrolled for the event in CSV format. (Farah)**
* UI Component: Export as CSV button
* Backend: generate CSV file

**US 02.07.01 As an organizer I want to send notifications to all entrants on the waiting list (Farah)**
* UI Component: notify all entrants button
* Backend: send signal to all entrants with their respective statuses

**US 02.07.02 As an organizer I want to send notifications to all selected entrants (Farah)**
* UI Component: notify only selected entrants button
* Backend: send signal to selected entrants

**US 02.07.03 As an organizer I want to send a notification to all cancelled entrants (Farah)**
* UI Component: notify cancelled entrants button
* Backend: send signal to cancelled entrants

# Admin:
**US 03.01.01 As an administrator, I want to be able to remove events. (Fadil)**
* UI Component: add remove event button to event details page for admins
* Backend: remove event from database

**US 03.02.01 As an administrator, I want to be able to remove profiles. (Masdee)**
* UI Component: add remove profile button
* Backend: remove user from database

**US 03.03.01 As an administrator, I want to be able to remove images. (Suhayb)**
* UI Component: add remove poster button to event details page
* Backend: remove poster from event object

**US 03.04.01 As an administrator, I want to be able to browse events. (Nafee)**
* UI Component: list all events 
* Backend: fetch all events from database and add to display

**US 03.05.01 As an administrator, I want to be able to browse profiles.**
* UI Component: list of all profiles 
* Backend: fetch all user profiles and display

**US 03.06.01 As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary. (Mashdee)**
* UI Component: along with list of all events, include poster as well
* Backend: fetch the poster of event and display with event

**US 03.07.01 As an administrator I want to remove organizers that violate app policy. (Mashdee)**
* Part of US 3.02.01: profiles will include organizer profiles

**US 03.08.01 As an administrator, I want to review logs of all notifications sent to entrants by organizers. (Farah)**
* UI Component: upon clicking user profile, button to review notification
* Backend: fetch notifications for user from database 
