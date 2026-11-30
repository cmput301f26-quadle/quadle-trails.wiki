Ran check workspace for CRC docs
Ran fetch current wiki CRC-Cards.md tail read-only
Ran download full wiki CRC-Cards.md to scratch
Ran check transcript for earlier CRC card text
Ran check initial transcript for full CRC cards
Ran list all CRC card headers in wiki_crc_orig.md
Analyzed wiki_crc_orig.md:L75-165
Analyzed wiki_crc_orig.md:L175-210
Analyzed wiki_crc_orig.md:L240-325
Analyzed wiki_crc_orig.md:L385-410
Analyzed wiki_crc_orig.md:L485-510
Analyzed AdminCampsiteScreen.kt:L1-40
Analyzed wiki_crc_orig.md:L326-384
Analyzed wiki_crc_orig.md:L410-484
Analyzed wiki_crc_orig.md:L511-558
Ran list files edited for wow factor · Exited with code 127
Ran list files edited for wow factor
Ran find matcher files and Wow Factor symbols
Analyzed Lottery.kt:L1-91
Analyzed WaitlistEntry.kt:L1-49
Analyzed Notification.kt:L1-39
Analyzed WaitlistRepository.kt:L1-100
Analyzed BrowseUiState.kt:L1-80
Analyzed CamperPreferences.kt:L1-34
Analyzed WaitlistRepository.kt:L101-191
Analyzed MatchResult.kt:L1-40
Analyzed LotteryContext.kt:L1-35
Analyzed CamperTagOption.kt:L1-86
Analyzed CampsiteMatcher.kt:L1-90
Analyzed PreferencesRepository.kt:L1-100
Analyzed CampsiteMatcher.kt:L91-170
Analyzed RollingLotteryEnrollmentToggle.kt:L1-100
Analyzed RollingLotteryEnrollmentToggle.kt:L250-316
Analyzed LotteryDraft.kt:L1-90
Analyzed BrowseScreen.kt:L935-1025
Analyzed TestingRoleViewModel.kt:L1-95
Analyzed MatchScoreBadge.kt:L1-90
Analyzed OwnerAmenitySuggestions.kt:L1-90
Analyzed CampMatchViewModel.kt:L1-95
Analyzed CampMatchBanner.kt:L1-95
Analyzed CampMatchNavigation.kt:L1-50
Analyzed LotteryFormViewModel.kt:L1-100
Ran list all CRC card titles in wiki copy
Analyzed FirestoreWaitlistRepository.kt:L230-330
Analyzed LotteryResultNotifications.kt:L1-100
Analyzed NotificationList.kt:L45-120
Ran verify exact symbol names in Wow Factor files
Created build_crc.py
Ran generate updated CRC Cards markdown file
Analyzed CRC-Cards-updated.md:L1-350
Analyzed CRC-Cards-updated.md:L351-641
Analyzed CRC-Cards-updated.md:L1-350

Note: both the text you pasted and the live GitHub Wiki `CRC-Cards.md` end mid-table at `<li>Admin` inside `AdminCampsiteViewModel / AdminCampsiteUiState / AdminRatingsUiState`, so I closed that truncated item cleanly with `<li>AdminCampsiteScreen</li></ul></td></tr>\n</table>` (matching [`AdminCampsiteScreen.kt`](file:///Users/chitkarshrathi/dev/301/quadle-trails/Trails/app/src/main/java/com/example/trails/ui/admin/AdminCampsiteScreen.kt)), updated the existing cards touched by CampMatch & Rolling Lottery, and appended the dedicated `## Wow Factor Features (CampMatch & Rolling Lottery)` section at the bottom.

````markdown
# CRC Cards

Initial object-oriented analysis of the most important anticipated classes for Quadle Trails. The cards match the screens and flows on the [UI Mockups & Storyboards](UI-Mockups-&-Storyboards) page.

> Design note: users hold a list of roles (the `Role` enum: `ENTRANT`, `OWNER`, `ADMIN`) instead of subclassing `User`, so one person can be an entrant, an owner, and an admin at the same time, and switch modes with the same profile. The EntrantRole, OwnerRole and AdminRole cards describe what each `Role` value permits; the domain classes below hold the data and behaviour. Each feature section lists its repositories, ViewModels and screens (MVVM).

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
<tr><td valign="top"><ul><li>Know the device ID that identifies the person, so no username or password is needed (the Firebase anonymous sign-in id, also the Firestore document id)</li><li>Recognise a returning device and load its existing profile</li><li>Know the name, email, and optional phone number, and let the user update them</li><li>Count as signed up only when name and email are filled in; until then the app shows Sign up and no campsites</li><li>Know the profile image URL, if one was uploaded</li><li>Know whether the person has opted out of notifications</li><li>Hold one or more roles, so one person can be an entrant, owner, and admin at once</li><li>Know which mode (camper, owner, or admin) is currently active; the user's data is the same in every mode</li><li>Know when the profile was created</li><li>Support profile deletion, which also removes the user's waitlist entries, reservations and profile photo</li><li>Can be removed by an admin, e.g. an owner who violates app policy</li></ul></td><td valign="top"><ul><li>Role</li><li>Image</li><li>Notification</li><li>WaitlistEntry</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Role (enum: <code>ENTRANT</code>, <code>OWNER</code>, <code>ADMIN</code>)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Name the roles a user can hold; shown in the app as Camper, Owner and Admin</li><li>Define the set of operations a user is permitted to perform, described in the EntrantRole, OwnerRole and AdminRole cards below</li><li>Let a user who holds several roles switch between them with the same profile (US 03.11.01)</li><li>Let new roles be added without changing the User class</li></ul></td><td valign="top"><ul><li>User</li><li>CurrentUser</li><li>ProfileViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">EntrantRole: <code>Role.ENTRANT</code> (shown as "Camper" in the app)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an entrant</li><li>Permit entrant operations: searching and filtering campsites, scanning QR codes, joining or leaving lotteries, reserving or declining a win, cancelling, and rating</li><li>Associate the entrant with their lottery entries, reservations, ratings, and received notifications</li><li>View the app policy and guidelines</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Lottery</li><li>WaitlistEntry</li><li>Reservation</li><li>Rating</li><li>Notification</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">OwnerRole: <code>Role.OWNER</code> (shown as "Owner" / "Hosting" in the app)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as a campsite owner</li><li>Permit owner operations: registering and editing campsites, sharing QR codes, creating and editing lotteries, viewing waitlists, booked dates and reservations, rejecting reservations, and notifying or messaging entrants</li><li>Associate the owner with their campsites, lotteries, and sent notifications and messages</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Lottery</li><li>Reservation</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminRole: <code>Role.ADMIN</code></th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Identify the user as an administrator</li><li>Permit moderation operations: browsing and removing campsites, profiles, and images, and removing owners who violate app policy</li><li>Review policy reports and either remove the owner or dismiss the reports</li><li>Review the logs of all notifications and of all owner-to-entrant messages</li><li>Allow switching to owner or camper mode with the same profile</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>Image</li><li>Report</li><li>Notification</li><li>Message</li></ul></td></tr>
</table>

---

## Campsites and availability

<table>
<tr><th colspan="2">Campsite</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its name, location name, map coordinates (latitude/longitude), and owner ID</li><li>Know its description/amenities, tags (including standardized CampMatch tags and <code>RollingLotteryConstants.TAG</code> for Rolling Lottery enrollment), rules, and cancellation policy</li><li>Know its maximum occupancy and price per night</li><li>Know its optional promo image URL (uploaded through <code>ImageRepository</code>)</li><li>Know the date ranges it is open (<code>availability</code>)</li><li>Know its average rating and number of ratings</li><li>Know which lottery it is currently in (<code>activeLotteryId</code>), if any</li><li>Validate its own fields before saving (<code>validate()</code>): name, location, description, rules and cancellation policy required, occupancy &ge; 1, price &ge; 0, and a valid map pin</li><li>Match search and filter criteria (name or place, dates, number of guests)</li><li>Provide summary information (name, location, maximum occupancy, rating) for lists and previews, and full details for its details screen</li><li>Provide the ID its unique QR code links to</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Availability</li><li>Lottery</li><li>QRCode</li><li>Image</li><li>Rating</li><li>Reservation</li><li>CampsiteRepository</li><li>ImageRepository</li><li>RollingLotteryConstants</li><li>CampsiteMatcher</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Availability</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know the date ranges the owner has marked the campsite as open (stored on the Campsite as a list of start/end ranges)</li><li>Convert between those ranges and the day-by-day selection on the register/edit calendar (<code>availabilityToDays</code>, <code>daysToAvailability</code>), using day keys (<code>dayKey</code>, <code>toDayKey</code>, <code>todayKey</code>)</li><li>Require at least one open date before a campsite can be saved</li><li>Work out which days are booked from the campsite&#x27;s ACTIVE reservations, start to end inclusive (<code>bookedDayKeys</code>), and which open days are still free (<code>openDayKeys</code>) (US 02.06.01)</li><li>Lock booked days so the owner can&#x27;t close them while editing</li><li>Treat days before today as no longer open, without changing the saved availability (<code>upcomingDays</code>)</li><li>Group days into consecutive runs for display, e.g. &quot;May 15&ndash;16&quot; (<code>consecutiveRuns</code>, <code>formatDayRuns</code>)</li><li>Supply the open, upcoming days a lottery winner can pick from</li></ul></td><td valign="top"><ul><li>Campsite</li><li>AvailabilityCalendar</li><li>CampsiteFormFields</li><li>Reservation</li><li>Lottery</li><li>BookedDatesViewModel</li><li>ReserveDatesViewModel</li></ul></td></tr>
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
<tr><td valign="top"><ul><li>Know its unique ID, owner ID, and user-facing name</li><li>Know which campsite(s) it covers</li><li>Know its registration window (open / close timestamps) and booking window</li><li>Know the number of winners to draw and the optional maximum waitlist capacity limit (<code>waitlistCapacity</code>)</li><li>Know its status: scheduled, registration open, or draw complete</li><li>Accept or refuse new waitlist entries based on the registration window, maximum capacity threshold, and whether the entrant already joined</li><li>Remove an entry when an entrant voluntarily leaves the waiting pool</li><li>Allow the owner to view the live list of enrolled entrants sorted by join date</li><li>Draw winners at random when registration closes; if entrants &le; winners, all entrants win</li><li>Know its rolling lottery cutoff days before booking start (<code>rollingCutoffDaysBeforeBooking</code>, default 2 days) and compute cutoff/expiry timestamps (<code>rollingCutoffMillis</code>, <code>isWithinRollingWindow</code>, <code>computeInviteExpiryMillis</code>)</li><li>Trigger win and loss notifications to entrants</li></ul></td><td valign="top"><ul><li>User</li><li>Campsite</li><li>WaitlistEntry</li><li>WaitlistRepository</li><li>Reservation</li><li>Notification</li><li>RollingLotteryEnrollmentToggle</li></ul></td></tr>
</table>

---

## Reservations

<table>
<tr><th colspan="2">Reservation</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know its Firestore document ID, entrant user ID, campsite ID, and optional winning lottery ID (null if booked directly)</li><li>Know the stay dates (<code>startDate</code>, <code>endDate</code>), party size, total price, creation timestamp, and contact details</li><li>Know its lifecycle status via <code>ReservationStatus</code>: <code>ACTIVE</code> (confirmed), <code>CANCELLED</code>, or <code>REJECTED</code> (alongside completed past stays)</li><li>Record that the entrant accepted the campsite rules (<code>rulesAccepted</code>) and when (<code>rulesAcceptedAt</code>) before persisting</li><li>Validate required booking fields (<code>validate()</code>: non-blank user/campsite IDs, party size &ge; 1, non-negative total price, and rules acceptance)</li><li>Apply a cancellation requested by the entrant, following the campsite&#x27;s cancellation policy</li><li>Apply a rejection by the owner, which notifies the entrant</li><li>Provide reservation details for booking confirmations, cancellation confirmations, and CSV export</li><li>Allow a rating once the stay is completed</li></ul></td><td valign="top"><ul><li>EntrantRole</li><li>OwnerRole</li><li>Campsite</li><li>Availability</li><li>ReservationStatus</li><li>ReservationRepository</li><li>WaitlistEntry</li><li>Notification</li><li>Message</li><li>Rating</li></ul></td></tr>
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
<tr><td valign="top"><ul><li>Know its recipients, subject, message, type, and timestamp, and related reservation if it has one (null if otherwise)</li><li>Types: lottery win, lottery loss, booking confirmation, cancellation (or rejection), owner update to a waitlist, and image removal</li><li>Know its related lottery (<code>lotteryId</code>), campsite (<code>campsiteId</code>), or reservation, expiration status (<code>expired</code>), optional acceptance/cutoff deadline (<code>expiresAt</code>), and attach a CSV for booking and cancellation confirmations</li><li>Provide information for the entrant&#x27;s notification list, the owner&#x27;s sent-notification history, and the admin&#x27;s notification logs</li></ul></td><td valign="top"><ul><li>User</li><li>Lottery</li><li>Reservation</li><li>OwnerRole</li><li>AdminRole</li><li>NotificationType</li><li>WaitlistEntry</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">NotificationType (enum: <code>RESERVE_CONFIRM</code>, <code>RESERVE_CANCEL</code>, <code>LOTTERY_SINGLE</code>, <code>LOTTERY_MULTI</code>, <code>LOTTERY_LOST</code>, <code>OWNER_MESSAGE</code>, <code>IMAGE_REMOVED</code>)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the types of notifications that can be sent in the app</li><li>Determine which notification card and actions are rendered in the user's notifications list</li></ul></td><td valign="top"><ul><li>Notification</li><li>NotificationList</li><li>NotificationLogViewModel</li></ul></td></tr>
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
<tr><td valign="top"><ul><li>Report is not a user story; it represents the evidence an admin reviews before removing an owner under US 03.07.01.</li><li>Know the reported owner and campsite, the reason (e.g. misleading photos, not as described, confirmed booking cancelled), the app rule broken, and the date</li><li>Know how many campers made the same report</li><li>Know its status: open, dismissed, or resolved by removing the owner</li><li>Provide the evidence an admin reviews before removing an owner who violates app policy</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>EntrantRole</li><li>Campsite</li><li>AdminRole</li></ul></td></tr>
</table>

---

## Waitlist Feature (UI & Data)

<table>
<tr><th colspan="2">WaitlistEntry</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Link one entrant to one specific lottery waitlist</li><li>Know the entrant's user ID and resolved display name</li><li>Know when the entrant joined, so the waitlist can be sorted chronologically</li><li>Know the entrant's party size (defaults to 1, requires &ge; 1)</li><li>Record whether the entrant agreed to campsite rules and the exact timestamp of agreement (<code>rulesAcceptedAt</code>)</li><li>Validate that all required fields (IDs, party size &ge; 1, campsite rules acceptance) are satisfied before persistence (<code>validate()</code>)</li><li>Know its lifecycle status: <code>WAITING</code>, <code>WON</code>, <code>LOST</code>, <code>DECLINED</code>, or <code>RESERVED</code></li><li>Know its rolling lottery invite acceptance deadline (<code>inviteExpiresAt</code>) when promoted to <code>WON</code></li><li>Record whether a winner reserved or declined their draw invitation, and expire the win if the invite deadline or booking window ends</li></ul></td><td valign="top"><ul><li>User</li><li>Lottery</li><li>WaitlistStatus</li><li>Campsite</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistRepository (Interface)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define real-time observation flow of all waitlist entries for a given lottery (<code>observeForLottery</code>)</li><li>Define real-time observation flow for a specific user's waitlist entry in a lottery (<code>observeEntry</code>)</li><li>Retrieve an entrant's existing entry (<code>getEntry</code>), all entries for a lottery (<code>getEntriesForLottery</code>), or total entry count (<code>getEntryCount</code>)</li><li>Persist new or updated waitlist entry records after model validation (<code>save</code>)</li><li>Delete an entrant's record when they leave the waiting list (<code>deleteEntry</code> / <code>leaveWaitlist</code>)</li><li>Update an entrant's waitlist lifecycle status (<code>updateStatus</code> to <code>WON</code>, <code>DECLINED</code>, <code>RESERVED</code>, etc.)</li><li>Enforce business validation rules for joining (<code>joinWaitlist</code>): verify positive party size, verify mandatory rules acceptance, and verify that lottery capacity has not been exceeded</li><li>Support Rolling Lottery draws, decline refills, and invite expiry reconciliation (<code>drawNextReplacement</code>, <code>drawLotteryRound</code>, <code>autoRollOnDecline</code>, <code>reconcileExpiredInvites</code>, <code>expireOverdueInvites</code>)</li></ul></td><td valign="top"><ul><li>WaitlistEntry</li><li>WaitlistStatus</li><li>Lottery</li><li>Notification</li><li>WaitlistFullException</li><li>RulesNotAcceptedException</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirestoreWaitlistRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>WaitlistRepository</code> using Firebase Firestore</li><li>Map lottery entries to the Firestore subcollection path: <code>lotteries/{lotteryId}/entries/{userId}</code></li><li>Provide continuous real-time data streaming for all entries or a single user's entry using Firestore snapshot listeners and Kotlin callback flows</li><li>Safely detach snapshot listeners on flow cancellation to prevent memory leaks</li><li>Sort entrant records in memory chronologically by join timestamp (earliest first)</li><li>Evaluate existing waitlist entry count against <code>maxCapacity</code> and reject enrollments exceeding capacity</li><li>Validate campsite rules acceptance before writing new entrant records to Firestore</li><li>Update entry status fields (<code>updateStatus</code>) or delete entrant documents from the subcollection upon voluntary withdrawal</li><li>Run Rolling Lottery draws and automatic decline/expiry refills (<code>drawLotteryRound</code>, <code>autoRollOnDecline</code>, <code>reconcileExpiredInvites</code>, <code>expireOverdueInvites</code>): check <code>isWithinRollingWindow</code>, stamp <code>inviteExpiresAt</code> via <code>computeInviteExpiryMillis</code>, pick <code>WAITING</code> entrants first with random fallback to <code>LOST</code> entries, and emit deduplicated win notifications (<code>notifications/lottery-roll-&lt;lotteryId&gt;-&lt;userId&gt;</code>) respecting <code>notificationsOptOut</code></li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>WaitlistEntry</li><li>WaitlistStatus</li><li>Lottery</li><li>Notification</li><li>WaitlistFullException</li><li>RulesNotAcceptedException</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FakeWaitlistRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>WaitlistRepository</code> in memory with sample waitlist entries (<code>TestWaitlistEntries.all</code>) for unit tests and Compose previews</li><li>Simulate real-time updates via <code>MutableStateFlow</code> for observing entries, joining with validation/capacity checks, leaving, and updating entry status</li><li>Implement Rolling Lottery draws, decline refills, and overdue invite expiry (<code>drawNextReplacement</code>, <code>drawLotteryRound</code>, <code>autoRollOnDecline</code>, <code>reconcileExpiredInvites</code>, <code>expireOverdueInvites</code>) in memory with optional lottery lookup and win notification emission for tests</li><li>Expose an optional <code>failure</code> exception property to test error handling paths</li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>WaitlistEntry</li><li>WaitlistStatus</li><li>Lottery</li><li>Notification</li><li>WaitlistFullException</li><li>RulesNotAcceptedException</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistExceptions (Domain Errors)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Provide strongly typed domain exceptions for waitlist constraint violations</li><li><code>WaitlistFullException</code>: Signal that an entrant cannot join because the lottery has reached its configured maximum capacity limit</li><li><code>RulesNotAcceptedException</code>: Signal that an entrant cannot join because they did not explicitly check and accept the campsite policies</li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>FirestoreWaitlistRepository</li><li>FakeWaitlistRepository</li><li>WaitlistViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistStatus (Enum)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the standardized lifecycle states of an entrant on a waitlist</li><li><code>WAITING</code>: Active entrant waiting for the random draw</li><li><code>WON</code>: Selected in the draw and invited to complete booking</li><li><code>LOST</code>: Not selected in the draw</li><li><code>DECLINED</code>: Won the draw but turned down the reservation invitation</li><li><code>RESERVED</code>: Won the draw and successfully booked their campsite reservation</li></ul></td><td valign="top"><ul><li>WaitlistEntry</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistUiState (Sealed State Hierarchy)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Represent the complete UI state machine for waitlist screens and sections</li><li><code>Loading</code>: Initial asynchronous data retrieval from Firestore</li><li><code>NotWaitlisted</code>: Entrant has not joined; encapsulates lottery details, campsite rules, entrant count, capacity status (<code>isFull</code>), and rules checkbox state</li><li><code>Waitlisted</code>: Entrant is currently in the lottery pool; encapsulates the user's active <code>WaitlistEntry</code>, lottery details, and total entrant count</li><li><code>Success</code>: Transient state reporting successful operations (e.g. joined or left)</li><li><code>Error</code>: Failure state encapsulating user-facing error messages, capacity bounds, and fallback entrant data</li></ul></td><td valign="top"><ul><li>WaitlistEntry</li><li>Lottery</li><li>Campsite</li><li>WaitlistViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Act as the primary state holder and business controller for waitlist interactions</li><li>Observe the active lottery from <code>LotteryRepository</code> and associated campsite from <code>CampsiteRepository</code></li><li>Observe real-time waitlist status and all entrants sorted by join date from <code>WaitlistRepository</code></li><li>Resolve current user identity and display name from <code>UserRepository</code></li><li>Expose reactive state streams (<code>uiState</code>, <code>entrants</code>, <code>lottery</code>, <code>campsite</code>)</li><li>Handle entrant agreement changes for campsite rules (<code>onRulesAgreementChanged</code>)</li><li>Validate preconditions—including rules acceptance, capacity, and registration window status (<code>registrationWindow</code>)—before joining via <code>joinWaitlist()</code></li><li>Handle entrant voluntary withdrawal via <code>leaveWaitlist()</code></li><li>Allow a winner to decline their lottery invitation via <code>declineWin()</code>, setting status to <code>DECLINED</code></li><li>Catch domain errors (<code>WaitlistFullException</code>, <code>RulesNotAcceptedException</code>) and map them to friendly UI messages</li><li>Trigger <code>expireOverdueInvites</code> when loading or refreshing a waitlist so lapsed rolling invitations roll forward promptly</li><li>Provide error dismissal (<code>clearError</code>) and manual state refresh (<code>refresh</code>) actions</li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>LotteryRepository</li><li>CampsiteRepository</li><li>UserRepository</li><li>RegistrationWindow</li><li>WaitlistUiState</li><li>WaitlistEntry</li><li>Lottery</li><li>Campsite</li><li>User</li><li>CurrentUser</li><li>WaitlistFullException</li><li>RulesNotAcceptedException</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistScreen / LotteryWaitlistScreen (UI Controllers)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>WaitlistScreen</code>: Serve as the top-level screen controller for entrant lottery participation (US 01.01.06, 01.02.01, 01.02.02, 01.04.03)</li><li>Connect navigation arguments (campsite ID and optional lottery ID) to <code>WaitlistViewModel</code> and observe <code>WaitlistUiState</code></li><li>Restrict "View Entrants List" access to the lottery's owners and participating collaborator owners</li><li>Embed <code>RulesAgreementSection</code> and <code>JoinLotterySection</code>, routing winner claims dynamically to <code>SelectCampsiteScreen</code> (multi-site) or <code>ReserveDatesScreen</code> (single-site), and winner declines to <code>declineWin()</code></li><li><code>LotteryWaitlistScreen</code>: Lightweight navigation wrapper bridging a <code>lotteryId</code> route argument to <code>WaitlistEntrantsScreen</code></li><li>Render <code>RollingLotteryBadge</code> with the formatted rolling cutoff date (<code>Draws run until ...</code>) when the campsite is enrolled in Rolling Lottery</li><li>Route back navigation and entrant roster inspection via <code>TrailsTopBar</code></li></ul></td><td valign="top"><ul><li>WaitlistViewModel</li><li>WaitlistUiState</li><li>WaitlistRoutes</li><li>TrailsTopBar</li><li>JoinLotterySection</li><li>RulesAgreementSection</li><li>RollingLotteryBadge</li><li>WaitlistEntrantsScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistEntrantsScreen (UI Controller)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Serve as the screen controller for inspecting lottery entrants (US 02.09.01, 02.11.01)</li><li>Observe real-time list of enrolled entrants and lottery parameters from <code>WaitlistViewModel</code></li><li>Display header metrics: total entrants count, available winner spots, draw date, and registration close date</li><li>Render chronologically sorted entrant cards showing user initials, name, party size, and join date</li><li>Surface error messages via snackbar and display an empty state indicator when no entrants have joined</li><li>Provide top bar back navigation and support entrant notification hooks (<code>onNotifyClick</code>)</li></ul></td><td valign="top"><ul><li>WaitlistViewModel</li><li>WaitlistEntry</li><li>Lottery</li><li>Campsite</li><li>TrailsTopBar</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">JoinLotterySection (Component Controller)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Reusable UI section presenting join, leave, claim, and decline controls across waitlist and campsite details screens</li><li>Display loading indicator when waitlist status is being verified</li><li>Render join button when not on waitlist, gated by rules agreement, lottery availability, and registration window status (<code>registrationClosedLabel</code>)</li><li>Display capacity full warning banner when lottery capacity is reached</li><li>Switch appearance by <code>WaitlistStatus</code>: render active waitlist badge and "Leave Lottery Pool" button when <code>WAITING</code>; render winner banner with "Claim Reservation" and "Decline Win" buttons when <code>WON</code>; render declined or confirmed status banners when <code>DECLINED</code> or <code>RESERVED</code></li><li>Render error banners upon operation failures</li></ul></td><td valign="top"><ul><li>WaitlistUiState</li><li>WaitlistEntry</li><li>WaitlistStatus</li><li>WaitlistViewModel</li><li>RegistrationWindow</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">RulesAgreementSection</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Display campsite rules, quiet hours, and cancellation policies to the entrant inside a scrollable card</li><li>Render mandatory acknowledgment checkbox ("I have read and agree to follow these campsite rules") with dynamic helper text</li><li>Communicate checkbox state toggles back to the controller</li><li>Prevent entrant from joining a lottery or confirming a reservation until rules are accepted</li></ul></td><td valign="top"><ul><li>Campsite</li><li>WaitlistViewModel</li><li>ConfirmReservationScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">WaitlistRoutes / waitlistGraph (Navigation)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define route constants and argument-safe route builder helpers for all waitlist and booking screens (<code>LOTTERY_WAITLIST</code>, <code>WAITLIST_SCREEN</code>, <code>WAITLIST_ENTRANTS</code>, <code>SELECT_CAMPSITE</code>, <code>RESERVE_DATES</code>, <code>CONFIRM_RESERVATION</code>, <code>CONFIRM_RESERVATION_DETAILS</code>)</li><li>Register composable destinations into the shared <code>NavGraphBuilder</code> and parse route parameters cleanly</li></ul></td><td valign="top"><ul><li>WaitlistScreen</li><li>LotteryWaitlistScreen</li><li>WaitlistEntrantsScreen</li><li>SelectCampsiteScreen</li><li>ReserveDatesScreen</li><li>ConfirmReservationScreen</li></ul></td></tr>
</table>

---

## Booking & Reservation Feature (UI & Data)

<table>
<tr><th colspan="2">ReservationStatus (Enum)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the lifecycle status values for confirmed campsite reservations</li><li><code>ACTIVE</code>: Reservation is confirmed and active</li><li><code>CANCELLED</code>: Reservation was cancelled by the entrant or owner</li><li><code>REJECTED</code>: Reservation was rejected or revoked by an owner or administrator</li></ul></td><td valign="top"><ul><li>Reservation</li><li>ReservationRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ReservationRepository (Interface)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define real-time flows for observing all reservations at a campsite (<code>observeForCampsite</code>) or held by a user (<code>observeForUser</code>)</li><li>Retrieve a single reservation by ID (<code>getById</code>)</li><li>Persist new or updated reservations and return the stored document ID (<code>save</code>)</li><li>Update the lifecycle status of an existing reservation (<code>updateStatus</code>) or delete a reservation permanently (<code>delete</code>)</li></ul></td><td valign="top"><ul><li>Reservation</li><li>ReservationStatus</li><li>FirestoreReservationRepository</li><li>FakeReservationRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirestoreReservationRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>ReservationRepository</code> backed by the Firestore <code>reservations</code> collection</li><li>Initialize Firestore lazily so JVM unit tests never prematurely touch Firebase</li><li>Stream real-time campsite and user reservations via snapshot listeners and Kotlin callback flows, cleaning up listeners on cancellation</li><li>Generate a document ID if missing or overwrite by ID when saving, update status strings, and delete documents</li><li>Log and recover gracefully with empty streams/null results on Firestore errors</li></ul></td><td valign="top"><ul><li>ReservationRepository</li><li>Reservation</li><li>ReservationStatus</li><li>Collections</li><li>Firebase Firestore</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FakeReservationRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>ReservationRepository</code> in memory seeded with <code>TestReservations.all</code> for local testing and Compose previews</li><li>Support real-time flows, lookups, saving, status updates, and deletion in memory</li><li>Expose an optional <code>failure</code> exception hook to test error states</li></ul></td><td valign="top"><ul><li>ReservationRepository</li><li>Reservation</li><li>ReservationStatus</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">SelectCampsiteViewModel / SelectCampsiteUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Manage loading, error, and success states (<code>SelectCampsiteUiState</code>) for multi-campsite lottery winners (US 01.04.02, 02.04.02)</li><li>Verify whether the user already holds an active reservation for the lottery and fail with an expired-invitation error if already booked</li><li>Load the winning <code>Lottery</code> and resolve all <code>Campsite</code> objects listed in <code>campsiteIds</code></li><li>Observe <code>PreferencesRepository</code> and compute CampMatch compatibility scores (<code>matchScores</code>) via <code>CampsiteMatcher.calculateMatch</code> when the camper has configured preferences</li><li>Expose a <code>loadCampsites()</code> retry action when fetching fails</li></ul></td><td valign="top"><ul><li>LotteryRepository</li><li>CampsiteRepository</li><li>ReservationRepository</li><li>PreferencesRepository</li><li>CampsiteMatcher</li><li>CurrentUser</li><li>Lottery</li><li>Campsite</li><li>SelectCampsiteScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">SelectCampsiteScreen</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Display the list of eligible campsites won in a multi-site lottery, separated by green "OR" dividers (<code>AlternativeDivider</code>)</li><li>Render campsite cards (<code>CampsiteSelectionCard</code>) showing photo, name, location, occupancy, a CampMatch <code>MatchScoreBadge</code> above the nightly rate when preferences are configured, and a selection button</li><li>Handle loading spinner and error/retry states (including expired invitations)</li><li>Navigate to <code>ReserveDatesScreen</code> with the selected campsite and lottery ID</li></ul></td><td valign="top"><ul><li>SelectCampsiteViewModel</li><li>SelectCampsiteUiState</li><li>MatchScoreBadge</li><li>TrailsTopBar</li><li>WaitlistRoutes</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ReserveDatesViewModel / ReserveDatesUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Compute open booking days by intersecting campsite availability with the lottery booking window, removing past days, and subtracting already-booked days from campsite and user reservations</li><li>Call <code>expireOverdueInvites</code> on load, check the entry&#x27;s <code>inviteExpiresAt</code> deadline alongside existing bookings, mark overdue or booked invitations expired (<code>isExpired = true</code>), and expose formatted <code>inviteDeadlineText</code></li><li>Prefill entrant contact details (name, email, phone) from <code>UserRepository</code> and manage form edits and guest counts within campsite occupancy bounds</li><li>Handle contiguous open date-range selection via <code>onDayTapped()</code></li><li>Allow the winner to decline the lottery invitation via <code>declineLottery()</code>, updating waitlist status to <code>DECLINED</code> and marking the win notification expired in Firestore</li></ul></td><td valign="top"><ul><li>LotteryRepository</li><li>CampsiteRepository</li><li>ReservationRepository</li><li>WaitlistRepository</li><li>UserRepository</li><li>CurrentUser</li><li>ReserveDatesScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ReserveDatesScreen / WinnerAvailabilityCalendar</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Display entrant contact inputs, guest count stepper, and an interactive calendar (<code>WinnerAvailabilityCalendar</code>) showing open, selected, and red booked/conflicting days</li><li>Surface expired-invitation warning banners, rolling invite deadline banners (<code>Respond by ...</code>), and double-booking notes</li><li>Navigate to <code>ConfirmReservationScreen</code> with chosen dates, guest count, and contact details when "Reserve" is tapped</li><li>Present a confirmation dialog before invoking <code>declineLottery()</code> when "Decline Lottery" is tapped</li></ul></td><td valign="top"><ul><li>ReserveDatesViewModel</li><li>ReserveDatesUiState</li><li>TrailsTopBar</li><li>WaitlistRoutes</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ConfirmReservationScreen</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Load campsite metadata, rules, and cancellation policy for final booking review (US 01.04.01, 01.04.02, 02.11.01)</li><li>Display a booking summary (campsite photo, stay dates, night count, guest count, dynamically computed total price) alongside <code>RulesAgreementSection</code></li><li>Validate against overlapping active reservations for the current user before saving</li><li>Persist the confirmed <code>Reservation</code> via <code>ReservationRepository</code>, update the waitlist entry to <code>WaitlistStatus.RESERVED</code>, and mark the lottery win notification as <code>expired = true</code> in Firestore</li><li>Pop intermediate booking screens cleanly back to the notifications or reservations list upon confirmation</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>ReservationRepository</li><li>WaitlistRepository</li><li>RulesAgreementSection</li><li>Reservation</li><li>WaitlistStatus</li><li>TrailsTopBar</li><li>CurrentUser</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ReservationList / ReservationViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Get a list of all reservations of the current user</li><li>If user has no reservations, display empty state; otherwise display the list</li><li>Filter and show reservations by active or past</li><li>Get campsite details, image, and name related to each reservation</li><li>Save a CSV export of a reservation to the user's device</li><li>Allow reservation cancellation and trigger a cancellation notification</li><li>Format timestamps for CSV export (<code>csvTimestamp</code>) and displayable date ranges (<code>timestampToString</code>)</li><li>Calculate reservation night count via helper in <code>NotificationList</code></li></ul></td><td valign="top"><ul><li>AppContainer</li><li>Campsite</li><li>Reservation</li><li>ReservationStatus</li><li>TrailsTopBar</li><li>NotificationList</li><li>ShellEmptyState</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirebaseTestSeeder</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Seed genuine Firestore documents on demand (campsites including Rolling Lottery enrollment via <code>RollingLotteryConstants.TAG</code>, multi-site win, single-site win, and lost lotteries with <code>rollingCutoffDaysBeforeBooking</code>, 24h win <code>inviteExpiresAt</code> deadlines, waitlist entries, winner notifications, and Alex Rivera&#x27;s (&quot;Not picked yet&quot;) rolling standby notifications) for end-to-end testing without waiting for scheduled draws</li><li>Purge legacy sample keys and stale entrant reservations before seeding to avoid duplicate cards</li><li>Provide <code>cleanAll()</code> to remove seeded test lotteries, waitlist entries, test notifications, and entrant reservations from Firestore to restore a clean default state</li></ul></td><td valign="top"><ul><li>Firebase Firestore</li><li>Collections</li><li>Lottery</li><li>WaitlistEntry</li><li>Notification</li><li>Reservation</li><li>RollingLotteryConstants</li><li>TestUsers</li></ul></td></tr>
</table>

---

## Notification Features (UI & Data)

<table>
<tr><th colspan="2">NotificationRepository (Interface)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe all notifications for a specific user (<code>observeForUser</code>) or across all users (<code>observeAll</code>) in real time</li><li>Get notifications already loaded for a user by ID (<code>getNotif</code>)</li><li>Send a notification to a given user ID (<code>sendNotif</code>), or send once under a stable key to prevent duplicates (<code>sendOnce</code>)</li><li>Check if a notification exists for a reservation confirmation (<code>checkNotif</code>) or cancellation (<code>checkCancelledNotif</code>)</li></ul></td><td valign="top"><ul><li>Notification</li><li>NotificationType</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FakeNotificationRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>NotificationRepository</code> in memory with sample notifications for development and tests</li><li>Support live flows, deduplicated <code>sendOnce</code>, opt-out checks, and reservation notification checks in memory</li></ul></td><td valign="top"><ul><li>Notification</li><li>NotificationType</li><li>Reservation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirestoreNotificationRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Read and write documents in the Firestore <code>notifications</code> collection</li><li>Observe live notifications for one user (<code>observeForUser</code>) or all users (<code>observeAll</code>)</li><li>Add notifications for a user (skipping when the user opted out) and support idempotent <code>sendOnce</code> writes</li><li>Check for existing confirmation or cancellation notifications for a specific reservation</li></ul></td><td valign="top"><ul><li>Notification</li><li>NotificationType</li><li>Reservation</li><li>Collections</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">NotificationList / NotificationViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Check if the current user has any notifications</li><li>Render the corresponding cards for each notification type, check <code>expiresAt</code> deadlines to display &quot;Respond by ...&quot; or expire overdue win actions, route winner/reservation actions, and on rolling &quot;Not picked yet&quot; cards observe the entrant&#x27;s <code>WaitlistEntry</code> and offer a <strong>Withdraw</strong> button (<code>leaveWaitlist</code>) while keeping them eligible in the pool by default</li><li>Calculate the number of nights a reservation lasts</li><li>Use <code>ReservationList.timestampToString</code> to format stay date ranges</li></ul></td><td valign="top"><ul><li>AppContainer</li><li>Campsite</li><li>Notification</li><li>NotificationType</li><li>ReservationList</li><li>WaitlistRepository</li><li>WaitlistEntry</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">LotteryResultNotifier</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>After the draw marks waitlist entries as won or lost, create the matching win or loss notification for the user (US 01.03.01, 01.03.02)</li><li>Choose single-campsite or multi-campsite win (attaching <code>inviteExpiresAt</code> and response deadline copy), or rolling &quot;Not picked yet&quot; vs. final loss from the lottery when <code>isRollingLottery</code> and <code>isWithinRollingWindow</code> apply</li><li>Send each result once per lottery per user (key <code>lottery-&lt;lotteryId&gt;-&lt;userId&gt;</code>)</li><li>Run when the Notifications tab opens (<code>sync</code>)</li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>LotteryRepository</li><li>NotificationRepository</li><li>WaitlistEntry</li><li>CampsiteRepository</li><li>UserRepository</li><li>RollingLotteryConstants</li><li>Lottery draw (Cloud Function)</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">NotificationsTabViewModel / NotificationsUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Load the current user&#x27;s notifications live and expose <code>Loading</code>, <code>Loaded</code> or <code>Error</code></li><li>Ask <code>LotteryResultNotifier</code> to create any missing win or loss notifications first</li><li>Retry after an error</li></ul></td><td valign="top"><ul><li>NotificationRepository</li><li>LotteryResultNotifier</li><li>CurrentUser</li><li>NotificationsScreen</li></ul></td></tr>
</table>

---

## Owner Notifications Feature (UI & Data)

<table>
<tr><th colspan="2">SentNotification / SentRecipient</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Record one message an owner sent to a lottery waitlist: owner, lottery, campsite name, subject, message and time sent</li><li>Keep the list of recipients (id, name, party size) as they were when it was sent</li></ul></td><td valign="top"><ul><li>OwnerRole</li><li>Lottery</li><li>Notification</li><li>SentNotificationRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">SentNotificationRepository (Interface) / FirestoreSentNotificationRepository / FakeSentNotificationRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Save a sent message and return its id</li><li>Observe one owner&#x27;s sent messages live, newest first (US 02.10.02)</li><li>Get one sent message by id for its details page</li><li>Firestore version: the <code>sentNotifications</code> collection; Fake version: in memory for tests</li></ul></td><td valign="top"><ul><li>SentNotification</li><li>OwnerNotifyContainer</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ComposeNotificationViewModel / ComposeUiState / NotifyForm</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Load the lottery, campsite name and current waitlist entrants as the recipients (US 02.10.01)</li><li>Hold the subject and message, and validate them: both required, message up to 500 characters</li><li>Send one <code>OWNER_MESSAGE</code> notification to each entrant (opted-out users are skipped) and save a <code>SentNotification</code> record</li><li>Report sending, sent or failed</li></ul></td><td valign="top"><ul><li>LotteryRepository</li><li>CampsiteRepository</li><li>WaitlistRepository</li><li>NotificationRepository</li><li>SentNotificationRepository</li><li>CurrentUser</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">SentNotificationsViewModel / SentNotificationDetailsViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>List everything the current owner has sent, newest first, with a filter by lottery (US 02.10.02)</li><li>Load one sent message with its full text and recipient list</li></ul></td><td valign="top"><ul><li>SentNotificationRepository</li><li>CurrentUser</li><li>SentNotificationsScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Owner notification screens (New notification, Sent notifications, Sent details)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>New notification: show "To: N entrants" with names, subject and message fields with a counter, and a "Notification sent" dialog</li><li>Sent notifications: list past messages; tapping one opens its details</li><li>Open from the "Notify entrants" button on the owner&#x27;s waitlist screen</li></ul></td><td valign="top"><ul><li>ComposeNotificationViewModel</li><li>SentNotificationsViewModel</li><li>OwnerNotifyRoutes</li><li>WaitlistEntrantsScreen</li><li>TrailsTopBar</li></ul></td></tr>
</table>

---

## Campsite Feature (UI & Data)

<table>
<tr><th colspan="2">CampsiteRepository (Interface)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define real-time observation of all campsites, an owner&#x27;s campsites, and a single campsite by ID</li><li>Fetch one campsite once by ID</li><li>Save a new or edited campsite and return its ID</li><li>Delete a campsite by ID</li><li>Let screens and ViewModels depend only on this interface, so the fake and Firestore versions can be swapped</li></ul></td><td valign="top"><ul><li>Campsite</li><li>FakeCampsiteRepository</li><li>FirestoreCampsiteRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirestoreCampsiteRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>CampsiteRepository</code> using the Firestore <code>campsites</code> collection</li><li>Stream live updates with snapshot listeners and Kotlin callback flows, removing listeners when the flow is cancelled</li><li>Query an owner&#x27;s campsites by <code>ownerId</code></li><li>Create a new document ID for a new campsite, or overwrite the existing document on edit</li><li>Delete a campsite document</li><li>Start Firebase lazily so JVM unit tests never touch it</li><li>On a Firestore error, log it and emit an empty result instead of crashing the app</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>CampsiteDocument</li><li>Campsite</li><li>Firebase Firestore</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampsiteDocument (Firestore mapping)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Convert a Campsite into a Firestore map (every field except the ID, which is the document ID)</li><li>Store availability as a list of <code>{start, end}</code> timestamps</li><li>Rebuild a Campsite from a Firestore document, falling back to defaults for missing or mistyped fields</li></ul></td><td valign="top"><ul><li>Campsite</li><li>FirestoreCampsiteRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FakeCampsiteRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>CampsiteRepository</code> in memory with sample campsites (<code>TestCampsites</code>) for development and tests</li><li>Assign IDs to new campsites, replace existing ones on edit, and delete them</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>Campsite</li><li>TestCampsites</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AppContainer</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Create one shared instance of each repository for the whole app, including persistent <code>preferencesRepository(context)</code> (<code>LocalPreferencesRepository</code>) for CampMatch</li><li>Choose the fake or Firestore implementation in one place, so no screen changes when the data source changes</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>LotteryRepository</li><li>WaitlistRepository</li><li>ReservationRepository</li><li>UserRepository</li><li>PreferencesRepository</li><li>LocalPreferencesRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">HostingViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe the current owner's campsites and lotteries (US 02.03.01)</li><li>Filter campsites by the search query (name or location)</li><li>Mark which campsites are in an active lottery and count them</li><li>Expose <code>HostingUiState</code> to the screen</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>LotteryRepository</li><li>CurrentUser</li><li>HostingScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampsiteFormViewModel / CampsiteFormFields</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Hold the register/edit form text as typed, including tags and open days (US 02.01.01, 02.01.02, 02.01.03)</li><li>Prefill the form from an existing campsite when editing</li><li>Take the photo picked with the shared image picker; on save, upload a newly picked photo to Storage (<code>ImageFolder.CAMPSITES</code>) and delete the photo it replaces</li><li>Observe the campsite&#x27;s reservations and lock its booked days on the calendar</li><li>Convert the form into a Campsite and show per-field errors from validation</li><li>Save through the repository and report success (with the new ID) or failure</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>ImageRepository</li><li>ReservationRepository</li><li>Campsite</li><li>Availability</li><li>ImagePicker</li><li>CampsiteFormScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">OwnerCampsiteViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe one campsite, its active lottery and its reservations for the owner&#x27;s details page (US 02.01.04)</li><li>Expose loading, not-found and loaded states</li><li>Format coordinates, open dates and rating for display</li><li>Provide the booked days so the calendar shows them in red</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>LotteryRepository</li><li>ReservationRepository</li><li>Availability</li><li>OwnerCampsiteScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampsiteMap (Map service)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Show a campsite's pin on a map using osmdroid with MapTiler tiles</li><li>Let the owner tap to drop or move the pin in a picker dialog</li><li>Build tile URLs from the MapTiler key and show the required map attribution</li></ul></td><td valign="top"><ul><li>Campsite</li><li>CampsiteFormScreen</li><li>OwnerCampsiteScreen</li><li>MapTiler</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AvailabilityCalendar</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Show a month calendar and let the owner tap days to mark them open or closed</li><li>Move between months</li><li>Show booked days in red and locked; grey out and lock days before today, even if they were marked open</li><li>Show a footer with the month&#x27;s open and booked counts, e.g. &quot;8 open &middot; 2 booked (May 15&ndash;16)&quot;</li><li>Show the open dates read-only on the owner&#x27;s details page</li></ul></td><td valign="top"><ul><li>Availability</li><li>CampsiteFormScreen</li><li>OwnerCampsiteScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Campsite screens (Hosting, Form, Owner details)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>HostingScreen</code>: the owner&#x27;s home with three tabs: Campsites (list with search and an Add button), Lotteries, and My Reservations</li><li><code>CampsiteFormScreen</code>: register or edit a campsite (photo, details, open dates, map pin, tags with <code>OwnerAmenitySuggestions</code>, <code>RollingLotteryEnrollmentToggle</code>, rules, cancellation policy)</li><li><code>OwnerCampsiteScreen</code>: show full campsite details with booked days in red, the shareable QR code, Edit, Create lottery and &quot;View booked dates&quot;, and the &quot;now live&quot; dialog after publishing</li><li>Stay stateless: draw the given state and pass user actions up to the ViewModel</li></ul></td><td valign="top"><ul><li>HostingViewModel</li><li>CampsiteFormViewModel</li><li>OwnerCampsiteViewModel</li><li>OwnerReservationsScreen</li><li>BookedDatesScreen</li><li>CampsiteMap</li><li>AvailabilityCalendar</li><li>CampsiteQrCard</li><li>OwnerAmenitySuggestions</li><li>RollingLotteryEnrollmentToggle</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">BookedDatesViewModel / BookedDatesUiState / BookedDatesScreen</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Let the owner pick one of their campsites and see its booked dates on a month calendar (US 02.06.01)</li><li>Observe the campsite&#x27;s reservations and work out booked and open days for each month</li><li>Summarize the month, e.g. &quot;1 reservation &middot; 2 of 10 open nights booked&quot; (<code>monthSummary</code>)</li><li>Open on the first month with bookings or open days (<code>initialBookedMonth</code>)</li><li>Tap a red day to show who booked it (<code>reservationOn</code>) and open that reservation</li><li>Show an empty state with &quot;Edit availability&quot; when the campsite has no open dates</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>ReservationRepository</li><li>UserRepository</li><li>Availability</li><li>CurrentUser</li><li>ReservationDetailsScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">OwnerReservationsViewModel / OwnerReservationsUiState / OwnerReservationsScreen</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>List reservations across the owner&#x27;s campsites, filterable by one campsite or all (US 02.07.01, 02.07.02, 02.07.03)</li><li>Sort each reservation into Active (upcoming ACTIVE), Past (finished stays) or Cancelled (cancelled or rejected) (<code>reservationFilterOf</code>)</li><li>Build each row with guest name, campsite, stay dates, nights, guests and reference (<code>buildOwnerReservationItems</code>, <code>formatStayDates</code>, <code>nightsOf</code>, <code>reservationReference</code>)</li><li>Show a banner after a reservation is rejected</li><li>Open a reservation&#x27;s details when tapped</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>ReservationRepository</li><li>UserRepository</li><li>CurrentUser</li><li>HostingScreen</li><li>ReservationDetailsScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ReservationDetailsViewModel / ReservationDetailsUiState / ReservationDetailsScreen</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Show one reservation with its guest, campsite, stay dates, party size, total and status</li><li>Let the owner reject an upcoming active reservation after a confirmation dialog (US 02.08.01): set it to <code>REJECTED</code>, which frees its booked days</li><li>Notify the guest of the rejection (<code>rejectionNotice</code>) unless they opted out of notifications</li><li>Report rejecting, done (with a summary for the banner) or failed with Try again; disable Reject for past or already cancelled stays</li><li>Open a chat with the guest (&quot;Message entrant&quot;, US 02.12.01)</li></ul></td><td valign="top"><ul><li>ReservationRepository</li><li>CampsiteRepository</li><li>UserRepository</li><li>NotificationRepository</li><li>Reservation</li><li>ReservationStatus</li><li>MessagingRoutes</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ImageRepository (Interface) / FirebaseImageRepository / FakeImageRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>One shared photo uploader for campsite photos and profile photos (US 02.01.02, 01.08.02)</li><li>Upload a picked photo into a folder (<code>ImageFolder.CAMPSITES</code> or <code>PROFILES</code>) and return its download URL</li><li>Delete a stored photo by URL; ignore URLs that aren&#x27;t in Storage and photos that are already gone</li><li>List every stored photo (<code>listAll</code>) so an admin can browse and remove them (US 03.06.01)</li><li><code>FirebaseImageRepository</code>: use Firebase Storage, signing in anonymously first if needed so Storage rules allow the write</li><li><code>FakeImageRepository</code>: keep photos in memory for tests</li></ul></td><td valign="top"><ul><li>ImageFolder</li><li>StoredImage</li><li>CampsiteFormViewModel</li><li>ProfileViewModel</li><li>AdminRemoval</li><li>Firebase Storage</li><li>FirebaseAuth</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ImagePicker (<code>rememberImagePicker</code>)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Open the system photo picker (images only) and hand back the picked photo&#x27;s local URI</li><li>Be reused by the campsite form, Edit profile and Sign up so every photo goes through the same picker and uploader</li></ul></td><td valign="top"><ul><li>CampsiteFormScreen</li><li>EditProfileScreen</li><li>SignUpScreen</li><li>ImageRepository</li></ul></td></tr>
</table>

---

## Identity, Profile & Roles Feature (UI & Data)

<table>
<tr><th colspan="2">CurrentUser</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Know which user the whole app is acting as, and give every screen that user's device id</li><li>Establish the identity through a <code>DeviceIdProvider</code> on launch (US 01.09.01)</li><li>Delete the identity and end the session after a profile is deleted (US 01.08.01)</li><li>Run the app as one of the sample users so every role can be tested without changing code</li></ul></td><td valign="top"><ul><li>DeviceIdProvider</li><li>TestUsers</li><li>IdentityViewModel</li><li>ProfileViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">DeviceIdProvider (Interface) / FixedDeviceIdProvider / FirebaseDeviceIdProvider</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define where the device identity comes from: read it, make sure one exists, and delete it</li><li><code>FixedDeviceIdProvider</code>: return one fixed id, used for sample users and tests</li><li><code>FirebaseDeviceIdProvider</code>: sign in anonymously with Firebase so the device gets a unique id with no username or password; used in release builds and for "This device" in testing</li><li>Make sure sample sessions are also signed in to Firebase (<code>ensureFirebaseSession</code>), so security rules see a signed-in user</li><li>Mask the id for display, e.g. <code>QD-••••-7A2F</code>; the last four characters match the Firebase user id</li></ul></td><td valign="top"><ul><li>CurrentUser</li><li>FirebaseAuth</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">UserRepository (Interface)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe all profiles, or one profile by device id</li><li>Get and save a profile (sign up)</li><li>Update only name, email and phone, never roles (US 01.07.03)</li><li>Update the profile photo (US 01.08.02) and the notification opt-out (US 01.10.01)</li><li>Change the active mode, only to a role the user holds, and add OWNER with "Become a host" (US 03.11.01)</li><li>Delete a profile, by the user (US 01.08.01) or by an admin (US 03.02.01)</li></ul></td><td valign="top"><ul><li>User</li><li>Role</li><li>FakeUserRepository</li><li>FirestoreUserRepository</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FirestoreUserRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>UserRepository</code> with the Firestore <code>users</code> collection, one document per device id</li><li>Stream profiles in real time and remove listeners when the flow is cancelled</li><li>Write only the changed fields, so roles are never overwritten by a profile edit</li></ul></td><td valign="top"><ul><li>UserRepository</li><li>User</li><li>Collections</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">FakeUserRepository / TestUsers</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Implement <code>UserRepository</code> in memory so the app and tests run without a server</li><li>Start from sample users: Priya Sharma (Camper), Alex Rivera (Second Camper, <code>TestUsers.ENTRANT_2_ID</code>), Daniel Whitehorse (Owner and Camper), Morgan Lee (Admin, Owner and Camper)</li></ul></td><td valign="top"><ul><li>UserRepository</li><li>User</li><li>AppContainer</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">IdentityViewModel / IdentityGate</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Establish the device identity before the app is shown, with retry on failure (US 01.09.01)</li><li>New device, or a profile without name and email: show Sign up and keep the campsites hidden until it is done</li><li>Right after signing up: show "You&#x27;re signed in" once, with the Firebase anonymous sign-in and device id</li><li>Recognised device: show Welcome Back, then open the app</li><li>Restart the app as the new user when the identity changes (e.g. after deleting the profile)</li></ul></td><td valign="top"><ul><li>CurrentUser</li><li>ProfileViewModel</li><li>Profile screens</li><li>SignUpScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ProfileUiState (Sealed State Hierarchy)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Represent the screen state: <code>Loading</code>, <code>NoProfile</code> (no profile, or not signed up yet), <code>Loaded</code>, <code>Deleted</code>, <code>Error</code></li><li>Hold the form and validate it: name and email required, valid email, phone empty or 7 to 15 digits</li><li>Build the profile saved at sign up; an unfinished profile keeps its roles (<code>signUpProfile</code>)</li><li>Track saving, deleting, photo changes and mode switching</li><li>Work out which modes a user may switch to, and whether to offer "Become a host"</li></ul></td><td valign="top"><ul><li>User</li><li>Role</li><li>ProfileViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ProfileViewModel</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Load the current user&#x27;s profile and expose <code>ProfileUiState</code></li><li>Sign up: validate the form, upload the optional photo, and save the profile under the device id (US 01.09.01)</li><li>Validate and save edits to name, email and phone (US 01.07.03)</li><li>Add, change or remove the profile photo (US 01.08.02)</li><li>Turn notifications on or off (US 01.10.01)</li><li>Delete the profile after confirmation: remove waitlist entries and reservations, then the profile and photo, then the identity (US 01.08.01)</li><li>Switch the active mode, or become a host (US 03.11.01)</li></ul></td><td valign="top"><ul><li>UserRepository</li><li>LotteryRepository</li><li>WaitlistRepository</li><li>ReservationRepository</li><li>ImageRepository</li><li>CurrentUser</li><li>ProfileUiState</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Profile screens (Sign up, Signed in, Welcome Back, Device profile, Profile, Profile deleted)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Sign up: optional photo, name, email and optional phone; the button stays disabled until name and email are filled (US 01.09.01)</li><li>Signed in: confirm the profile is saved, with the Firebase anonymous sign-in and device id</li><li>Welcome Back: show the photo and name, the "Recognized on this device" badge and the device id as a small chip</li><li>Device profile: explain no password is needed, link to Profile and App policy, and show the sample user switcher in testing builds</li><li>Profile: edit name, email, phone and photo, turn notifications on or off, save, and delete with a confirmation dialog (US 01.07.03, 01.08.01, 01.08.02, 01.10.01)</li><li>Profile deleted: start over at Sign up</li></ul></td><td valign="top"><ul><li>ProfileViewModel</li><li>ModePill</li><li>NotificationSetting</li><li>CurrentUser</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">ModePill / ChooseModeScreen ("Use Quadle as")</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Show the current mode as a coloured pill (Admin, Owner or Camper)</li><li>Open a sheet listing only the roles the user holds, mark the current one, and switch with "Switch to …" (US 03.11.01)</li><li>After switching, open that mode's home screen</li></ul></td><td valign="top"><ul><li>ProfileViewModel</li><li>Role</li><li>TrailsApp navigation</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">NotificationSetting (NotificationSettingRow / NotificationSettingContent)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Show the "Notifications" switch in Settings, on when the user receives notifications (US 01.10.01)</li><li>Move the switch only after the change is saved, and show an error if saving fails</li></ul></td><td valign="top"><ul><li>ProfileViewModel</li><li>SettingsScreen</li></ul></td></tr>
</table>


---

## Admin Moderation Feature (UI & Data)

<table>
<tr><th colspan="2">AdminRemoval</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Work out what removing a campsite would delete (<code>campsiteImpact</code>): the lotteries that only cover this campsite, their waitlist entries, and the campsite's ratings</li><li>Remove a campsite (<code>removeCampsite</code>, US 03.01.01): delete every lottery that only covers it together with its waitlist entries, take it out of joint lotteries shared with other campsites (without the owner's locked-settings check), delete its ratings, then delete the campsite</li><li>Work out what removing a profile would delete (<code>profileImpact</code>): the user's campsites and lottery entries</li><li>Remove a profile (<code>removeProfile</code>, US 03.02.01): remove the user's campsites, delete their waitlist entries in every lottery, then delete the user</li><li>Remove an owner who violates app policy (<code>removeOwner</code>, US 03.07.01): remove their profile, then mark their open reports as owner removed; or dismiss the reports (<code>dismissReports</code>) when no violation is found</li><li>Remove a rating that violates app policy (<code>removeRating</code>, US 03.09.01) and recalculate the campsite's average and count</li><li>Remove only the written review of a rating (<code>removeReview</code>, US 03.10.01): keep the score, clear the text and mark it <code>reviewRemoved</code></li><li>Remove an image that violates app policy (<code>removeImage</code>, US 03.03.01): clear it from every campsite and profile using it, delete the file from Storage, and send each affected owner or user one <code>IMAGE_REMOVED</code> notification unless they opted out</li><li>Refuse to remove a missing campsite, user, rating or image, and stop an admin from removing their own profile</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>LotteryRepository</li><li>WaitlistRepository</li><li>UserRepository</li><li>RatingRepository</li><li>ReportRepository</li><li>ImageRepository</li><li>NotificationRepository</li><li>Campsite</li><li>Lottery</li><li>WaitlistEntry</li><li>User</li><li>Rating</li><li>Report</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminHomeViewModel / AdminHomeUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe the current admin, all campsites, users, reports, notifications and stored images</li><li>Build the greeting for the time of day ("Good morning / afternoon / evening, &lt;first name&gt;") with <code>greeting(hour)</code></li><li>Provide live counts for the Campsites, Profiles and Images tiles (<code>buildAdminHomeState</code>)</li><li>Provide the Needs review card: the number of open reports and how old the oldest one is (US 03.07.01)</li><li>Provide the Notification logs card with the number of notifications sent this week (US 03.08.01)</li><li>Show the mode pill so the admin can switch to camper or owner mode (US 03.11.01)</li></ul></td><td valign="top"><ul><li>UserRepository</li><li>CampsiteRepository</li><li>ReportRepository</li><li>NotificationRepository</li><li>ImageRepository</li><li>CurrentUser</li><li>ModePill</li><li>AdminHomeScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminCampsitesViewModel / AdminCampsitesUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe every campsite and every user (US 03.04.01)</li><li>Pair each campsite with its owner's name, and filter the list by a search on campsite name, location or owner</li><li>Provide the list subtitle and count line (<code>buildAdminCampsitesState</code>, <code>adminCampsiteSubtitle</code>, <code>adminCampsiteCountLine</code>)</li><li>Keep the current search text</li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>UserRepository</li><li>Campsite</li><li>User</li><li>AdminCampsitesScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">AdminCampsiteViewModel / AdminCampsiteUiState / AdminRatingsUiState</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Load one campsite by id and report Loading, NotFound or Loaded</li><li>Provide the owner's name, rating label and the lottery, entry and rating counts that removal would delete</li><li>Build the "Remove campsite?" message with correct plurals (<code>removeCampsiteMessage</code>)</li><li>List the campsite's ratings and reviews with each reviewer's name (<code>buildAdminRatingItems</code>, US 03.09.01, US 03.10.01)</li><li>Build the "Remove rating?" and "Remove review?" messages (<code>removeRatingMessage</code>, <code>removeReviewMessage</code>)</li><li>Track the removal state (confirming, removing, error) for the campsite, a rating or a review, and run each removal through <code>AdminRemoval</code></li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>UserRepository</li><li>LotteryRepository</li><li>WaitlistRepository</li><li>RatingRepository</li><li>AdminCampsiteScreen</li></ul></td></tr>
</table>

---

## Wow Factor Features (CampMatch & Rolling Lottery)

<table>
<tr><th colspan="2">CamperPreferences</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Hold the camper&#x27;s CampMatch discovery criteria: <code>preferredTags</code>, optional <code>maxPricePerNight</code>, optional <code>minOccupancy</code>, <code>prioritizeHighWinOdds</code>, and optional <code>minRating</code></li><li>Report whether any preference is active via <code>isConfigured</code> so badges and sorting only appear once the user sets preferences</li></ul></td><td valign="top"><ul><li>CampsiteMatcher</li><li>PreferencesRepository</li><li>CampMatchViewModel</li><li>BrowseViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CamperTagOption / CamperTagRegistry / TagCategory</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Define the canonical catalog of campsite amenity, scenery, activity, and camping-style tags (including <code>Rolling Lottery</code>) grouped by <code>TagCategory</code></li><li>Provide <code>CamperTagRegistry.options</code> and case-insensitive prefix/substring lookup via <code>search(query)</code></li><li>Keep owner tag selection and camper preference filtering aligned on consistent tag strings</li></ul></td><td valign="top"><ul><li>CamperPreferences</li><li>CampMatchViewModel</li><li>CampMatchScreen</li><li>BrowseScreen</li><li>OwnerAmenitySuggestions</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">LotteryContext / MatchResult / MatchScoreBreakdown</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>LotteryContext</code>: encapsulate active lottery winner count, current waitlist size, and capacity to compute <code>estimatedWinProbability</code></li><li><code>MatchScoreBreakdown</code>: hold weighted component scores (<code>tagScore</code>, <code>oddsScore</code>, <code>budgetScore</code>, <code>ratingScore</code>)</li><li><code>MatchResult</code>: pair a <code>campsiteId</code> with its overall <code>matchPercentage</code> (0&ndash;100), readable <code>matchHighlights</code>, and <code>breakdown</code></li></ul></td><td valign="top"><ul><li>CampsiteMatcher</li><li>Lottery</li><li>CampMatchItem</li><li>MatchScoreBadge</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampsiteMatcher</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Compute compatibility scores in pure Kotlin via weighted criteria: tags/amenities (40%), lottery win odds (25%), nightly budget fit (20%), and star rating quality (15%), applying a party-size occupancy penalty when <code>maxOccupancy &lt; minOccupancy</code></li><li>Score an individual campsite (<code>calculateMatch</code>) or sort all campsites descending by match percentage (<code>rankCampsites</code>)</li><li>Generate human-readable highlight reasons (matching amenities, win odds, budget fit, capacity) and support case-insensitive tag comparison (<code>matchesTag</code>)</li></ul></td><td valign="top"><ul><li>Campsite</li><li>CamperPreferences</li><li>LotteryContext</li><li>MatchResult</li><li>MatchScoreBreakdown</li><li>BrowseUiState</li><li>SelectCampsiteViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">PreferencesRepository (Interface) / LocalPreferencesRepository / InMemoryPreferencesRepository</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Provide a reactive stream (<code>observePreferences</code>), synchronous snapshot (<code>getPreferences</code>), and persistence (<code>savePreferences</code>) for <code>CamperPreferences</code></li><li><code>LocalPreferencesRepository</code>: persist camper preferences across app restarts using Android <code>SharedPreferences</code></li><li><code>InMemoryPreferencesRepository</code>: store preferences in a <code>MutableStateFlow</code> for JVM unit tests and Compose previews</li></ul></td><td valign="top"><ul><li>CamperPreferences</li><li>AppContainer</li><li>CampMatchViewModel</li><li>BrowseViewModel</li><li>SelectCampsiteViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampMatchViewModel / CampMatchUiState / CampMatchItem</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Observe campsites, lotteries, active waitlist sizes, and persisted <code>CamperPreferences</code> in real time to build <code>LotteryContext</code> per active lottery</li><li>Manage amenity tag search queries (<code>CamperTagRegistry.search</code>), preference toggles, budget limits, and high-win-odds weighting</li><li>Rank campsites through <code>CampsiteMatcher.rankCampsites</code> and persist updated preferences through <code>PreferencesRepository</code></li></ul></td><td valign="top"><ul><li>CampsiteRepository</li><li>LotteryRepository</li><li>WaitlistRepository</li><li>PreferencesRepository</li><li>CampsiteMatcher</li><li>CampMatchScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampMatchScreen / CampMatchNavigation</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Register the <code>camp_match</code> Compose navigation route (<code>CAMP_MATCH_ROUTE</code>, <code>campMatchDestination</code>)</li><li>Render searchable amenity chips grouped by <code>TagCategory</code>, budget/win-odds controls, and ranked <code>CampMatchItem</code> cards with <code>MatchScoreBadge</code> and highlight reasons</li><li>Route entrant taps to campsite details or lottery waitlist enrollment</li></ul></td><td valign="top"><ul><li>CampMatchViewModel</li><li>CampMatchNavigation</li><li>MatchScoreBadge</li><li>CamperTagRegistry</li><li>TrailsApp</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">CampMatchBanner / MatchScoreBadge / OwnerAmenitySuggestions</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>CampMatchBanner</code>: reusable entry banner linking to the CampMatch preference matcher</li><li><code>MatchScoreBadge</code>: colour-coded pill displaying <code>CampMatch XX</code> (green &ge; 70, amber &ge; 40, muted &lt; 40) on Home, CampMatch, and multi-site selection cards</li><li><code>OwnerAmenitySuggestions</code>: one-tap suggested tag chips on <code>CampsiteFormScreen</code> filtering out tags already present on the listing</li></ul></td><td valign="top"><ul><li>CampsiteMatcher</li><li>CamperTagRegistry</li><li>BrowseScreen</li><li>CampsiteSummaryCard</li><li>SelectCampsiteScreen</li><li>CampsiteFormScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Home CampMatch Integration (BrowseViewModel / BrowseUiState / BrowseScreen / CampsiteSummaryCard / CampsiteDetailsScreen)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>BrowseViewModel</code> / <code>BrowseUiState</code>: observe <code>PreferencesRepository</code>, compute <code>matchScores</code> via <code>applyCampMatchOrdering</code>, persist preference sheet changes, and toggle CampMatch score sorting on the Home screen</li><li><code>BrowseScreen</code>: render CampMatch quick-preference filter controls and sort-by-match pill alongside search and filters</li><li><code>CampsiteSummaryCard</code>: display <code>MatchScoreBadge</code> above the nightly rate when preferences are configured</li><li><code>CampsiteDetailsScreen</code>: display <code>RollingLotteryBadge</code> with the formatted rolling cutoff date (<code>Draws run until ...</code>) when the campsite has an active rolling lottery</li></ul></td><td valign="top"><ul><li>PreferencesRepository</li><li>CampsiteMatcher</li><li>CamperTagRegistry</li><li>MatchScoreBadge</li><li>RollingLotteryBadge</li><li>AppContainer</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">RollingLotteryEnrollmentToggle / RollingLotteryBadge / RollingLotteryConstants</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li><code>RollingLotteryConstants</code> / <code>isRollingLottery</code>: standardize the <code>&quot;Rolling Lottery&quot;</code> campsite tag and test tags, and detect enrollment case-insensitively</li><li><code>RollingLotteryEnrollmentToggle</code>: reusable owner toggle card (supporting tag-based binding on <code>CampsiteFormScreen</code> and boolean + cutoff-day stepper binding in lottery forms, bounded by <code>MAX_ROLLING_CUTOFF_DAYS</code>)</li><li><code>RollingLotteryBadge</code>: entrant-facing pill indicating Rolling Lottery auto-refill is active and displaying <code>Draws run until &lt;date&gt;</code> when a cutoff date is known</li></ul></td><td valign="top"><ul><li>Lottery</li><li>Campsite</li><li>CampsiteFormScreen</li><li>LotteryWizard</li><li>LotteryEditContent</li><li>WaitlistScreen</li><li>CampsiteDetailsScreen</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Lottery Rolling Configuration (LotteryDraft / LotteryFormUiState / LotteryFormViewModel / LotteryWizard / LotteryEditContent)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Store <code>rollingCutoffDaysBeforeBooking</code> in <code>LotteryDraft</code> (via <code>withRollingCutoffDays</code>) and carry over or override campsite Rolling Lottery enrollment in <code>LotteryFormUiState</code></li><li>Sync <code>&quot;Rolling Lottery&quot;</code> tags onto selected campsites owned by the current host when saving a lottery in <code>LotteryFormViewModel</code></li><li>Expose <code>RollingLotteryEnrollmentToggle</code> and cutoff day stepper inside <code>WinnersStep</code> / <code>ReviewStep</code> (<code>LotteryWizard</code>) and <code>LotteryEditBody</code> (<code>LotteryEditContent</code>)</li></ul></td><td valign="top"><ul><li>Lottery</li><li>Campsite</li><li>LotteryRepository</li><li>CampsiteRepository</li><li>RollingLotteryEnrollmentToggle</li><li>RollingLotteryConstants</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">Rolling Refill &amp; Expiry Engine (FirestoreWaitlistRepository / FakeWaitlistRepository / WaitlistRepository)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Check <code>Lottery.isWithinRollingWindow</code> before running rolling draws so refills automatically stop once the owner&#x27;s pre-booking cutoff passes</li><li>Promote replacement winners from <code>WAITING</code> entrants first with fair random fallback to <code>LOST</code> entries, stamping 24-hour deadlines (<code>computeInviteExpiryMillis</code>, capped at the rolling cutoff) in <code>inviteExpiresAt</code></li><li>Automatically decline and refill when a winner declines (<code>autoRollOnDecline</code>) or when invite deadlines lapse (<code>reconcileExpiredInvites</code>, <code>expireOverdueInvites</code>), and notify promoted campers once via <code>notifications/lottery-roll-&lt;lotteryId&gt;-&lt;userId&gt;</code> while respecting <code>notificationsOptOut</code></li></ul></td><td valign="top"><ul><li>WaitlistRepository</li><li>WaitlistEntry</li><li>WaitlistStatus</li><li>Lottery</li><li>Notification</li><li>ReserveDatesViewModel</li><li>WaitlistViewModel</li></ul></td></tr>
</table>

<table>
<tr><th colspan="2">TestingRoleViewModel / TestingRoleGate (Rolling Lottery Multi-Camper Testing)</th></tr>
<tr><th>Responsibilities</th><th>Collaborators</th></tr>
<tr><td valign="top"><ul><li>Support launching debug sessions as Priya Sharma (<code>TestUsers.ENTRANT_ID</code>) or Alex Rivera (<code>TestUsers.ENTRANT_2_ID</code>) via <code>selectSecondCamper()</code> and saved state restoration</li><li>Re-seed missing sample profiles from <code>TestUsers.all</code> on startup so Rolling Lottery decline-and-refill flows between two campers can be tested live against Firestore</li></ul></td><td valign="top"><ul><li>TestUsers</li><li>UserRepository</li><li>CurrentUser</li><li>FixedDeviceIdProvider</li><li>TestingRoleDialog</li><li>FirebaseTestSeeder</li></ul></td></tr>
</table>
````