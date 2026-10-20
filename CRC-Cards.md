# CRC Cards

> **Design note:** users hold **roles** (composition) instead of subclassing `User`, so one person can be an entrant, an owner, and an admin at the same time. 

---

## Users and roles

<table>
  <tr>
    <th colspan="2">User</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know the device ID that identifies the person, so no username or password is needed</td>
    <td>Role</td>
  </tr>
  <tr>
    <td>Know and update name, email, and phone number</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Know the profile image, if one was uploaded</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>Know whether the person has opted out of notifications</td>
    <td>WaitlistEntry</td>
  </tr>
  <tr>
    <td>Hold one or more roles, so one person can be an entrant, owner, and admin at once</td>
    <td>Reservation</td>
  </tr>
  <tr>
    <td>Delete itself along with its waitlist entries, reservations, and images</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Role (abstract)</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Define a set of actions a user is allowed to perform in the app</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Let new roles be added without changing the User class</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">EntrantRole</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Search and filter campsites by location, date, and number of guests</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Join or leave the waitlist of an active lottery, from details or a QR scan</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Accept a lottery win by choosing a campsite and dates, or decline it</td>
    <td>WaitlistEntry</td>
  </tr>
  <tr>
    <td>Confirm the campsite rules before reserving</td>
    <td>Reservation</td>
  </tr>
  <tr>
    <td>View active and past reservations, and cancel an active one</td>
    <td>Rating</td>
  </tr>
  <tr>
    <td>Rate a campsite after a stay</td>
    <td>QRCode</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">OwnerRole</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Register campsites and update their details</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>View the list of campsites they own</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Create and update lottery listings for one or more campsites</td>
    <td>WaitlistEntry</td>
  </tr>
  <tr>
    <td>View waitlist entrants and send them notifications</td>
    <td>Reservation</td>
  </tr>
  <tr>
    <td>View active, past, and cancelled reservations, and booked dates</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Reject a reservation, e.g. for a forest fire, triggering a refund notice</td>
    <td>Message</td>
  </tr>
  <tr>
    <td>Message an entrant who is reserving their campsite</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">AdminRole</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Browse all campsites and remove any of them</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Browse all profiles and remove any of them</td>
    <td>User (other profiles)</td>
  </tr>
  <tr>
    <td>Browse uploaded images and remove inappropriate ones</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>Remove campsite owners who violate app policy</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Review logs of all notifications and owner-to-entrant messages</td>
    <td>Message</td>
  </tr>
</table>

---

## Campsites and availability

<table>
  <tr>
    <th colspan="2">Campsite</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know its name, location, map coordinates, and owner</td>
    <td>OwnerRole</td>
  </tr>
  <tr>
    <td>Know its description/amenities, tags, rules, and cancellation policy</td>
    <td>Availability</td>
  </tr>
  <tr>
    <td>Know its maximum occupancy and price per night</td>
    <td>QRCode</td>
  </tr>
  <tr>
    <td>Know its optional promo image</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>Compute its average rating from entrant ratings</td>
    <td>Rating</td>
  </tr>
  <tr>
    <td>Provide summary info for lists and full details for the details screen</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Provide its unique QR code</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Availability</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know the dates the owner has marked the campsite as open</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Know which of those dates are already booked</td>
    <td>Reservation</td>
  </tr>
  <tr>
    <td>Check whether a requested date range is free before reserving</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Mark dates booked when a reservation is made, and free them on cancel or reject</td>
    <td></td>
  </tr>
  <tr>
    <td>Supply the dates a lottery&#x27;s booking period can be chosen from</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">QRCode</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Generate a unique code that links to one campsite&#x27;s details</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Resolve a scanned code back to that campsite</td>
    <td></td>
  </tr>
</table>

---

## Lotteries

<table>
  <tr>
    <th colspan="2">Lottery</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know which campsite(s) it covers</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Know its registration period and booking period</td>
    <td>Availability</td>
  </tr>
  <tr>
    <td>Know the number of winners and the optional waitlist capacity</td>
    <td>WaitlistEntry</td>
  </tr>
  <tr>
    <td>Accept or refuse new waitlist entries based on period and capacity</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Automatically draw winners at random when registration ends</td>
    <td></td>
  </tr>
  <tr>
    <td>Trigger win and loss notifications to entrants</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">WaitlistEntry</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Link one entrant to one lottery</td>
    <td>EntrantRole</td>
  </tr>
  <tr>
    <td>Know when the entrant joined</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Know its status: waiting, won, lost, declined, or reserved</td>
    <td></td>
  </tr>
  <tr>
    <td>Be removed when the entrant leaves the waitlist</td>
    <td></td>
  </tr>
</table>

---

## Reservations

<table>
  <tr>
    <th colspan="2">Reservation</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know the entrant, campsite, dates, number of guests, and total price</td>
    <td>EntrantRole</td>
  </tr>
  <tr>
    <td>Know its status: active, past, cancelled, or rejected</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Record that the entrant accepted the campsite rules</td>
    <td>Availability</td>
  </tr>
  <tr>
    <td>Cancel itself at the entrant&#x27;s request, or be rejected by the owner</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Send confirmation of booking or cancellation</td>
    <td></td>
  </tr>
  <tr>
    <td>Export its details to a downloadable CSV</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Rating</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know the entrant, the campsite, and the score given</td>
    <td>EntrantRole</td>
  </tr>
  <tr>
    <td>Update the campsite&#x27;s average rating when created or changed</td>
    <td>Campsite</td>
  </tr>
</table>

---

## Communication and media

<table>
  <tr>
    <th colspan="2">Notification</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know its recipient, message, and time sent</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Know its type: win, loss, confirmation, cancellation, rejection, or owner message</td>
    <td>Lottery</td>
  </tr>
  <tr>
    <td>Skip delivery if the recipient has opted out</td>
    <td>Reservation</td>
  </tr>
  <tr>
    <td>Let an owner see the notifications they have sent</td>
    <td>OwnerRole</td>
  </tr>
  <tr>
    <td>Keep a log of every notification for admin review</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Message</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know the sender (owner), recipient (entrant), and related reservation</td>
    <td>OwnerRole</td>
  </tr>
  <tr>
    <td>Know its content and time sent</td>
    <td>EntrantRole</td>
  </tr>
  <tr>
    <td>Keep a log of every message for admin review</td>
    <td>Reservation</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">Image</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Know who uploaded it and where the file is stored</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Know its type: campsite promo image or profile image</td>
    <td>Campsite</td>
  </tr>
  <tr>
    <td>Be removable by an admin</td>
    <td></td>
  </tr>
</table>