# CRC Cards

Initial object-oriented analysis of the most important anticipated classes for Quadle Trails.

> Design note: users hold roles (composition) instead of subclassing `User`, so one person can be an entrant, an owner, and an admin at the same time. Role classes describe what a user is permitted to do; the domain classes below hold the data and behaviour. Controllers and data storage will be added during design, following MVC.

---

## Users and roles

<table>
<tr><th colspan="2">User</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the device ID that identifies the person, so no username or password is needed</li><li>Know and update name, email, and phone number</li><li>Know the profile image, if one was uploaded</li><li>Know whether the person has opted out of notifications</li><li>Hold one or more roles, so one person can be an entrant, owner, and admin at once</li><li>Support profile deletion and coordinated cleanup of associated records</li><li>Can be removed by an admin, e.g. an owner who violates app policy</li></ul></td><td valign="top"><ul><li>Role</li><li>Image</li><li>Notification</li><li>WaitlistEntry</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Role (abstract)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the set of operations a user is permitted to perform</li><li>Let new roles be added without changing the User class</li></ul></td><td valign="top"><ul><li>User</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">EntrantRole</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an entrant</li><li>Permit entrant operations: searching campsites, joining or leaving lotteries, reserving, cancelling, and rating</li><li>Associate the entrant with their lottery entries, reservations, and ratings</li></ul></td><td valign="top"><ul><li>User</li><li>Lottery</li><li>WaitlistEntry</li><li>Reservation</li><li>Rating</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">OwnerRole</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as a campsite owner</li><li>Permit owner operations: managing campsites and lotteries, viewing waitlists and reservations, rejecting reservations, and notifying or messaging entrants</li><li>Associate the owner with their campsites and lotteries</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Lottery</li><li>Reservation</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminRole</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an administrator</li><li>Permit administrative and moderation operations: removing campsites, profiles, images, and policy-violating owners, and reviewing notification and message logs</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Image</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

---

## Campsites and availability

<table>
<tr><th colspan="2">Campsite</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its name, location, map coordinates, and owner</li><li>Know its description/amenities, tags, rules, and cancellation policy</li><li>Know its maximum occupancy and price per night</li><li>Know its optional promo image</li><li>Know its average rating from entrant ratings</li><li>Match search and filter criteria (location, date, number of guests)</li><li>Provide summary information for lists and full details for its details screen</li><li>Provide its unique QR code</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Availability</li><li>Lottery</li><li>QRCode</li><li>Image</li><li>Rating</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Availability</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the dates the owner has marked the campsite as open</li><li>Know which of those dates are already booked</li><li>Check whether a requested date range is free</li><li>Mark dates booked when a reservation is made, and free them when it is cancelled or rejected</li><li>Supply the dates a lottery&#x27;s booking period can be chosen from</li></ul></td><td valign="top"><ul><li>Campsite</li><li>Reservation</li><li>Lottery</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">QRCode</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Encode a unique link to one campsite&#x27;s details</li><li>Resolve a scanned code to that campsite</li></ul></td><td valign="top"><ul><li>Campsite</li></ul></td></tr>
</table>

---

## Lotteries

<table>
<tr><th colspan="2">Lottery</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know which campsite(s) it covers</li><li>Know its registration period and booking period</li><li>Know the number of winners and the optional waitlist capacity</li><li>Accept or refuse new waitlist entries based on the registration period and capacity</li><li>Remove an entry when the entrant leaves the waitlist</li><li>Automatically draw winners at random when registration ends</li><li>Trigger win and loss notifications to entrants</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Campsite</li><li>Availability</li><li>WaitlistEntry</li><li>Notification</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistEntry</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Link one entrant to one lottery</li><li>Know when the entrant joined</li><li>Know its status: waiting, won, lost, declined, or reserved</li><li>Record whether a winner reserved or declined their win</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>Lottery</li><li>Reservation</li></ul></td></tr>
</table>

---

## Reservations

<table>
<tr><th colspan="2">Reservation</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the entrant, campsite, dates, number of guests, and total price</li><li>Know its status: active, past, cancelled, or rejected (rejected stays distinct; the owner&#x27;s Cancelled view may show both)</li><li>Record that the entrant acknowledged the campsite rules before reserving</li><li>Apply a cancellation requested by the entrant</li><li>Apply a rejection by the owner, which triggers a refund notice to the entrant</li><li>Provide reservation details for booking and cancellation confirmations</li><li>Provide reservation details for CSV export</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>OwnerRole</li><li>Campsite</li><li>Availability</li><li>WaitlistEntry</li><li>Notification</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Rating</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the entrant, the campsite, and the score given</li><li>Contribute its score to the campsite&#x27;s average rating</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>Campsite</li></ul></td></tr>
</table>

---

## Communication and media

<table>
<tr><th colspan="2">Notification</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its recipient, message, type, timestamp, and delivery status</li><li>Types: win, loss, booking confirmation, cancellation, rejection and refund notice, owner notification</li><li>Record whether delivery was sent or skipped because the recipient opted out</li><li>Provide information for an owner&#x27;s sent-notification history and for admin review</li></ul></td><td valign="top"><ul><li>User</li><li>Lottery</li><li>Reservation</li><li>OwnerRole</li><li>AdminRole</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Message</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the sender (owner), recipient (entrant), and related reservation</li><li>Know its content and time sent</li><li>Provide information for admin review of owner-to-entrant messages</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>EntrantRole</li><li>Reservation</li><li>AdminRole</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Image</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know who uploaded it and its stored file reference</li><li>Know its type: campsite promo image or profile image</li><li>Be removable by an admin</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>AdminRole</li></ul></td></tr>
</table>