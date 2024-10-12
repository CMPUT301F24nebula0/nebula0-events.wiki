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
| Create new events (add event details, posters, and other media)  | Event |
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
|hold facility info||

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

# Image

# Profile

# QRCode

# Notification

# DeviceManager



