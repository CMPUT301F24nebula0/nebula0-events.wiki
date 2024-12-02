This page describes the architecture of our Database - describing each collections and its name, key, fields, and subcollections.

# Collection Types

## Users
**Key:**<br>
userID (user's device ID provided by Android - string)

**Values:**
* admin - bool
* email - string
* facilityID - string (null if not organizer)
* fcmToken - string (used to generate notifications using Firestore Cloud Messaging)
* name - string
* notificationsEnabled - bool
* phone - string (optional, can be blank)
* profilePicture - URL for retrievel in Firebase Storage
* organizerEvents - OrganizerEventsSubcollection
* entrantEvents - EntrantEventsSubcollection

### EntrantEventsSubcollection
**Key:**<br>
eventID

**Values**:
* status - ENUM(WAITLISTED, SELECTED, CONFIRMED, CANCELED)

### OrganizerEventsSubcollection
**Key:**<br>
eventID

**Values**:
* status - ENUM(OPEN,CLOSED)

<br><br>
## Events
**Key:**<br>
eventID - Unique identifier produced for the event (string)

**Values:**
* createdDateTime - date
* eventDate - date
* eventDescription - string
* eventName - string
* geolocationRequired - bool
* geolocationRequirement - int
* hashedQRCode - string
* numberOfAttendees - int
* organizerID - string
* poster - URL (links to resource in FB storage)
* qrCodeData - string
* waitlistCapacity - int
* waitlistRequired - bool
* EventRegistrants - EventRegistrantsSubcollection

Note that an organizer can only have one facility and that all their events must be held at this facility so we can retrieve location info through the organizerID

### EventRegistrants
**Key:**<br>
deviceID - Unique Identifier of user who has registered

**Values:**
* geolocation - geopoint (null for events without geolocation req)
* status - ENUM(WAITLISTED, SELECTED, CONFIRMED, CANCELED)

<br><br>
## Facilities
**Key:**<br>
facilityID-Unique identifier produced for the facility (string)

**Values:**
* address - string
* name - string
* organizerID - string

<br><br>
## Notifications
**Key:**<br>
userID

**Value:** 
* UserNotificationSubcollection

### UserNotificationSubcollection
**Key:**<br>
notifID - unique identifier produced for each notification

**Values:**
* eventID - string
* message - string
* timestamp - date
* title - string
<br><br>
# More info on Storage
All images (profile pictures and event posters) are stored in Firebase Storage and retrieved using an access URL stored in the Database.

# More info on Notification Generation
Notifications are generated using a Firebase Function `notifyUserOnDocumentAdd`, which listens to Notifications collection.
When a new document is added, the function is triggered and generates a notification for the user via Firebase Clouse Messaging