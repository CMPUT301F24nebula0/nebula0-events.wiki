# Entrant
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Join the waiting list for a specific event  | Event |
| Unjoin from a waiting list  | Event  |
|Provide and update personal information (name, email, phone number)|Profile|
|Upload and manage profile picture|Profile|
|Receive notification (selected/not selected for an event)|Notification|
|Accept or decline an invitation to sign up for an event|Event, Notification|
|View event details using QR code scanning|Event|
|Auto-login using device identification|DeviceManager|

# Organizer
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Create new events for their facility (add event details, posters, and other media)  | Event, Facility |
| Generate and store a unique QR code for each event|QRCode|
| View the list of participants and manage waiting lists|Event, Entrant|
| Notify entrants of event status (selected, canceled, updates)|Notification, Entrant|
| Draw new participants when an entrant cancels or declines| Notification, Entrant|
|Limit the number of entrants for an event|Event|
|Update or cancel events and notify participants|Event, Notification|

# Admin
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Remove inappropriate or expired events|Event|
| Remove users who violate app policies|Entrant Organizer|
|Remove images, event posters, or any media that violates guidelines|Event,Profile|
|Browse events, profiles, and images to ensure platform integrity| Event, Image, Entrant,Organizer|
|Remove facilities that violate app policies|Organizer, Facility|

# Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Stores all events hosted and created by its organizer|Organizer, Event|
|Holds facility info, including location and organizer|Organizer|

# Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Manage event details (name, date, time, description, facility)|Facility, Organizer|
|Store and manage event participants and waiting lists| Entrant|
|Select entrants from the waiting list using the lottery system|Entrant, Lottery|
|Replace entrants who cancel or decline an invitation|Entrant|
|Allow QR code-based event access and participation|QRCode, Entrant|
|Provide event details to entrants when queried or scanned| QRCode, Entrant|
|Notify participants about their event status (invited, declined, etc.)|Notification|

# Lottery
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Randomly select participants from the waiting list based on event capacity|Event, Entrant|
|Draw replacement participants if a selected entrant cancels or declines|Event, Entrant|

# Image
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Upload and manage event posters and profile pictures|Profile, Event|
|Remove or update event posters as needed|Organizer, Admin|

# Profile
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Store and manage personal information (name, email, phone number, etc.)|Entrant|
|Allow entrants to update their personal details|Entrant|
|Store and manage profile picture (upload, remove, or generate default profile picture)|Entrant, Image|

# QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Generate unique QR codes for each event|Event, Organizer|
|Allow entrants to scan QR codes to view event details and sign up|Entrant, Event|
|Store and retrieve hash data for verification|Event|

# Notification
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Send notifications to entrants when selected or not selected for an event|Entrant, Event|
|Notify organizers when participants confirm or decline an event invitation|Organizer, Entrant|
|Allow entrants to opt in or out of notifications from organizers and admins|Entrant|

# DeviceManager
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|Identify the entrant's device for auto-login|Entrant, Profile|
|Handle security and token-based authentication|Entrant|

