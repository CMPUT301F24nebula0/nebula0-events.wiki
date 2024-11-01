# Collection Types
## Users
**Key:**<br>
userID (user's device ID provided by Andriod - string)

**Values:**
* name - string
* email - string
* phone - string
* profilePicture - URL
* notificationsEnabled - bool
* facilityProfile - facilityID or blank for entrant only
* isAdmin - bool
* organizerEvents - list of eventID
* entrantEvents - EntrantEventsSubcollection

### EntrantEventsSubcollection
**Key:**<br>
eventID

**Values**:
* status - ENUM(WAITLISTED, SELECTED, CONFIRMED, CANCELED)


## Events
**Key:**<br>
eventID - Unique identifier produced for the event (string)

**Values:**
* organizerID - userID
* eventName - string
* registrationDeadline - date
* capacity - int
* qrID - hash or URL
* registrationOpen - bool (closes when date passes or at capacity)
* waitlistedParticipants - list of userID
* selectedParticipants - list of userID
* confirmedParticipants - list of userID
* canceledParticipants - list of userID
* might be easier to go for a similar subcollection style as EntrantEventsSubcollection here instead of 4 lists

Note that an organizer can only have one facility and that all their events must be held at this facility so we can retrieve location info through the organizerID


## qrCodes
**Key:**<br>
qrID-hash or URL

**Values:**
* eventID

## Facilities
**Key:**<br>
facilityID-Unique identifier produced for the facility (string)

**Values:**
* name-string
* location-TBD
* organizer-userID

## Notifications
**Key:**<br>
userID
**Value:** 
* UserNotificationSubcollection

### UserNotificationSubcollection
**Key:**<br>
notifID-unique identifier produced for each notification

**Values:**
* timestamp - date
* message - string
* associatedEvent - eventID
* TODO: consider adding notification type enum to allow user to take action from a conditionally rendered notifications view

# Usage

## Entrant Usage
### Entrant Registers
1. User acquires qrID by scanning code
2. App retrieves associated event ID by qrCode(qrID).eventID
3. App looks up event info using Events(eventID) and renders for user
4. User clicks register button
5. App modifies Events: Events(eventID).waitlistedParticipants.add(userID)
6. If (5.) succeeds, App modifies Users: Users(userID).EntrantEventsSubcollection.add(eventID, status = WAITLISTED)

### Entrant Unregisters
1. User clicks unregister button
2. App modifies Events: Events(eventID).waitlistedParticipants.remove(userID)
3. App modifies Users: Users(userID).EntrantEventsSubcollection(eventID).delete()

### Entrant Confirms
1. User hits confirm button
2. App modifies Events:
* Events(eventID).waitlistedParticipants.remove(userID)
* Events(eventID).confirmedParticipants.add(userID)
3. App modifies Users: User(userID).EntrantEventsSubcollection(eventID).status = CONFIRMED

### Entrant Cancels
1. User hits cancel button
2. App modifies Events:
* Events(eventID).waitlistedParticipants.remove(userID)
* Events(eventID).canceledParticipants.add(userID)
3. App modifies Users: User(userID).EntrantEventsSubcollection(eventID).status = CANCELED


## Organizer Usage
### Organizer Creates/Updates Event
1. User enters info and hits confirm
2. App modifies Events: Events.add/update(eventID, ...details)

### Send Notifications To Entrants
1. User selects Send Notification to <target_group> e.g. Confirmed Entrants for an event
2. App retrieves info from Events: Events(eventID).confirmedParticipants
2. App generates notifications for each user: Notification(userID).add(notifID, time, message, eventID)

## General Usage
### User Update Their Info
1. Users(userID) used to populate fields
2. When user confirms changes, update Users(userID)
### Granting Admin Privileges
A user is turned into an admin through setting isAdmin=true in that user's Document in the Users Collection of the database
### User Browses Notifications
1. App retrieves and displays notifs: Notifications(userID)