# Problem Description
Traditional event registration systems often favor users who can access the registration site first. This creates accessibility challenges for individuals with work, family, or physical limitations.

To solve this, our app introduces a **lottery system** for event registration.  
Participants can express interest by joining a waiting list during a defined registration period. Once registration closes, the system randomly selects entrants to be offered a spot. Selected users can confirm or decline, and declined spots are automatically reallocated through another random draw.

## Key Features

### Lottery Pooling System
- Event organizers can manage a waiting list of interested entrants.
- Once registration closes, organizers can trigger a lottery draw to randomly select participants.
- Declined spots automatically trigger a redraw to fill the vacancy.

### QR Code Integration
- Each event generates a unique QR code.
- Entrants can scan the QR code to:
  - View event details  
  - Join the waiting list directly from their device

### Firebase Integration
- Firebase is used for:
  - Storing event and user data  
  - Managing real-time updates (e.g., check-ins, registration status)  
  - Authentication and cloud synchronization

### Multi-User Roles
- **Entrant:** Registers interest and joins event waiting lists.  
- **Organizer:** Creates and manages events, performs draws, and handles participant lists.  
- **Administrator:** Manages application infrastructure, user permissions, and system-level settings.

### Image Upload
- Organizers can upload event posters or promotional images during event creation.

### Optional Geolocation Verification
- The app can optionally verify the entrant’s location (as reported by their device) to ensure regional or local eligibility.
## Example Scenario

### Swimming Lessons Example
You visit your local recreation centre and see a poster for *Beginner Swimming Lessons*.  
You scan the QR code and join the waiting list.  
After the registration closes, the system randomly selects 20 children from all entrants.  
If your child isn’t selected, you’re notified and placed on standby in case a spot opens later.

## Actor Roles

| **Actor** | **Description** |
|------------|------------------|
| **Entrant** | A user who joins the waiting list to express interest in an event. |
| **Organizer** | A user or entity responsible for creating and managing events. |
| **Administrator** | Administrators have elevated privileges that allow them to manage users, events, and system assets. Their primary responsibilities include maintaining data integrity, enforcing community guidelines, and monitoring platform activity. |
