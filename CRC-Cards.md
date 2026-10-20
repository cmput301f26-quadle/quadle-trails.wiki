# CRC Cards

Initial object-oriented analysis of the most important anticipated classes for Quadle Trails. The cards match the screens and flows on the [UI Mockups & Storyboards](UI-Mockups-&-Storyboards) page.

> Design note: users hold roles (composition) instead of subclassing `User`, so one person can be an entrant, an owner, and an admin at the same time. Role classes describe what a user is permitted to do; the domain classes below hold the data and behaviour. Controllers and data storage will be added during design, following MVC.

## Terminology

The user stories and the app screens use slightly different words for the same things. They mean the same thing on every wiki page.

| User story term | Term used in the app / storyboards | Meaning |
| :--- | :--- | :--- |
| **Entrant** | **Camper** | A person who searches campsites, enters lotteries and books stays |
| **Campsite owner** | **Owner** (the **Hosting** screen) | A person or organization that lists campsites and runs lotteries |
| **Admin** | **Admin** | A person who moderates the app |
| **Waiting list / waitlist** | **Lottery pool** | The list of entrants who joined a lottery before the draw |
| **Profile** | **Device profile** | The user account, identified by the device (no username or password) |

---

## Users and roles

<table>
<tr><th colspan="2">User</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the device ID that identifies the person, so no username or password is needed</li><li>Recognise a returning device and load its existing profile</li><li>Know and update name, email, and phone number</li><li>Know the profile image, if one was uploaded</li><li>Know whether the person has opted out of notifications</li><li>Hold one or more roles, so one person can be an entrant, owner, and admin at once</li><li>Know which mode (camper, owner, or admin) is currently active; the user's data is the same in every mode</li><li>Support profile deletion, which also removes the user's waitlist entries and reservations</li><li>Can be removed by an admin, e.g. an owner who violates app policy</li></ul></td><td valign="top"><ul><li>Role</li><li>Image</li><li>Notification</li><li>WaitlistEntry</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Role (abstract)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the set of operations a user is permitted to perform</li><li>Let new roles be added without changing the User class</li></ul></td><td valign="top"><ul><li>User</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">EntrantRole (shown as "Camper" in the app)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an entrant</li><li>Permit entrant operations: searching and filtering campsites, scanning QR codes, joining or leaving lotteries, reserving or declining a win, cancelling, and rating</li><li>Associate the entrant with their lottery entries, reservations, ratings, and received notifications</li><li>View the app policy and guidelines</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Lottery</li><li>WaitlistEntry</li><li>Reservation</li><li>Rating</li><li>Notification</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">OwnerRole (shown as "Owner" / "Hosting" in the app)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as a campsite owner</li><li>Permit owner operations: registering and editing campsites, sharing QR codes, creating and editing lotteries, viewing waitlists, booked dates and reservations, rejecting reservations, and notifying or messaging entrants</li><li>Associate the owner with their campsites, lotteries, and sent notifications and messages</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Lottery</li><li>Reservation</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminRole</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an administrator</li><li>Permit moderation operations: browsing and removing campsites, profiles, and images, and removing owners who violate app policy</li><li>Review policy reports and either remove the owner or dismiss the reports</li><li>Review the logs of all notifications and of all owner-to-entrant messages</li><li>Allow switching to owner or camper mode with the same profile</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Image</li><li>Report</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

---

## Campsites and availability

<table>
<tr><th colspan="2">Campsite</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its name, location, map coordinates, and owner</li><li>Know its description/amenities, tags, rules, and cancellation policy</li><li>Know its maximum occupancy and price per night</li><li>Know its optional promo image</li><li>Know its average rating and number of ratings</li><li>Know whether it is currently part of a lottery</li><li>Match search and filter criteria (name or place, dates, number of guests)</li><li>Provide summary information (name, location, maximum occupancy, rating) for lists and previews, and full details for its details screen</li><li>Provide its unique QR code</li><li>When removed, cancel its upcoming reservations so the guests are notified</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Availability</li><li>Lottery</li><li>QRCode</li><li>Image</li><li>Rating</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Availability</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the dates the owner has marked the campsite as open</li><li>Know which of those dates are already booked</li><li>Check whether a requested date range is free</li><li>Mark dates booked when a reservation is made, and free them when it is cancelled or rejected</li><li>Supply the open dates a lottery winner can pick from during the booking period</li><li>Provide the booked-dates calendar for the owner</li></ul></td><td valign="top"><ul><li>Campsite</li><li>Reservation</li><li>Lottery</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">QRCode</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Encode a unique link to one campsite&#x27;s details</li><li>Provide an image of the code the owner can share or save</li><li>Resolve a scanned code to that campsite, or report that the code is not a valid campsite code</li><li>Be removed by an admin, which also removes its lotteries, waitlist entries and reservations</li></ul></td><td valign="top"><ul><li>Campsite</li></ul></td></tr>
</table>

---

## Lotteries

<table>
<tr><th colspan="2">Lottery</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its name and which campsite(s) it covers</li><li>Know its registration period (opens / closes) and booking period</li><li>Know that the draw runs automatically when registration closes</li><li>Know the number of winners and the optional waitlist capacity</li><li>Know its status: scheduled, registration open, or draw complete</li><li>Accept or refuse new waitlist entries based on the registration period, the capacity, and whether the entrant already joined</li><li>Remove an entry when the entrant leaves the waitlist</li><li>Allow the owner to edit its details until the draw</li><li>Validate its dates, e.g. the booking period cannot overlap registration</li><li>Draw winners at random when registration ends; if fewer people enter than there are winners, everyone who entered wins</li><li>Handle a draw with no entrants</li><li>Keep the remaining entrants in line in case a winner does not book</li><li>Trigger win and loss notifications to entrants</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Campsite</li><li>Availability</li><li>WaitlistEntry</li><li>Notification</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistEntry</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Link one entrant to one lottery</li><li>Know when the entrant joined, so the owner&#x27;s waitlist can be sorted by join date</li><li>Know the party size and the entrant&#x27;s preferred dates</li><li>Know its status: waiting, won, lost, declined, or reserved</li><li>Record whether a winner reserved or declined their win, and expire the win if the booking period ends first</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>Lottery</li><li>Reservation</li></ul></td></tr>
</table>

---

## Reservations

<table>
<tr><th colspan="2">Reservation</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its reference number (e.g. #QR-1048)</li><li>Know the entrant, campsite, dates, number of guests, contact details, and total price</li><li>Know its status: active (confirmed), past (completed), cancelled, or rejected (rejected stays distinct; the owner&#x27;s Cancelled view may show both)</li><li>Record that the entrant accepted the campsite rules, and when, before the reservation is confirmed</li><li>Apply a cancellation requested by the entrant, following the campsite&#x27;s cancellation policy</li><li>Apply a rejection by the owner, which notifies the entrant</li><li>Provide reservation details for booking and cancellation confirmations</li><li>Provide reservation details for CSV export</li><li>Allow a rating once the stay is completed</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>OwnerRole</li><li>Campsite</li><li>Availability</li><li>WaitlistEntry</li><li>Notification</li><li>Message</li><li>Rating</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Rating</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the entrant, the campsite, and the reservation it is for</li><li>Know the score given (1 to 5 stars) and an optional written review</li><li>Contribute its score to the campsite&#x27;s average rating</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>Campsite</li><li>Reservation</li></ul></td></tr>
</table>

---

## Communication and moderation

<table>
<tr><th colspan="2">Notification</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its sender (an owner or the system), recipients, subject, message, type, and timestamp</li><li>Types: lottery win, lottery loss, booking confirmation, cancellation, rejection, and owner update to a waitlist</li><li>Know its related lottery or reservation, and attach a CSV for booking and cancellation confirmations</li><li>Record its delivery status per recipient: delivered, failed, or skipped because the recipient opted out</li><li>Provide information for the entrant&#x27;s notification list, the owner&#x27;s sent-notification history, and the admin&#x27;s notification logs</li></ul></td><td valign="top"><ul><li>User</li><li>Lottery</li><li>Reservation</li><li>OwnerRole</li><li>AdminRole</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Message</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the sender (owner), recipient (entrant), and related reservation</li><li>Know its content (up to 500 characters) and time sent</li><li>Provide read-only information for the admin&#x27;s message logs</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>EntrantRole</li><li>Reservation</li><li>AdminRole</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Image</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know who uploaded it and its stored file reference</li><li>Know its type: campsite promo image or profile image</li><li>Know whether it has been flagged for review</li><li>Be removable by an admin, which notifies the uploader</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>AdminRole</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Report</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul>Report is not a user story; it represents the evidence an admin reviews before removing an owner under US 03.07.01.<li>Know the reported owner and campsite, the reason (e.g. misleading photos, not as described, confirmed booking cancelled), the app rule broken, and the date</li><li>Know how many campers made the same report</li><li>Know its status: open, dismissed, or resolved by removing the owner</li><li>Provide the evidence an admin reviews before removing an owner who violates app policy</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>EntrantRole</li><li>Campsite</li><li>AdminRole</li></ul></td></tr>
</table>
