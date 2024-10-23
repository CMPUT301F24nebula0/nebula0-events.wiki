# Users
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
* organizedEvents - list of eventID
* registeredEvents - RegisteredEventsSubcollection

## RegisteredEventsSubcollection
**Key:**<br>
eventID

Values:
* status - ENUM(WAITLISTED, SELECTED, CONFIRMED)

# Events
**Key:**<br>
eventID - Unique identifier produced for the event (string)

**Values:**
* organizerID - userID
* eventName - string
* registrationDeadline - date
* capacity - int
* qrCode - hash or URL
* registrationOpen - bool (closes when date passes or at capacity)
* waitlistedParticipants - list of userID
* selectedParticipants - list of userID
* confirmedParticipants - list of userID

Note that an organizer can only have one facility and that all their events must be held at this facility so we can retrieve location info through the organizerID


# qrCodes
**Key:**<br>
qrCode-hash or URL

**Values:**
* eventID

# Facilities
**Key:**<br>
facilityID-Unique identifier produced for the facility (string)

**Values:**
* name-string
* location-TBD
* organizer-userID

# Notifications
**Key:**<br>
userID
**Value:** 
* UserNotificationSubcollection

## UserNotificationSubcollection
**Key:**<br>
notifID-unique identifier produced for each notification

**Values:**
* timestamp - date
* message - string