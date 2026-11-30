
# CRC Cards

Final object-oriented analysis of the classes and components implemented in Quadle Trails, including Part 4 user stories and the CampMatch and Rolling Lottery wow factors. The cards correspond to the screens and flows documented on the [UI Mockups & Storyboards](UI-Mockups-&-Storyboards) page.

> Design note: Users hold a list of roles (`Role.ENTRANT`, `Role.OWNER`, `Role.ADMIN`) instead of subclassing `User`. One person can be an entrant, owner and administrator using the same profile. The application follows the MVVM architecture with domain models, repositories, ViewModels, UI states and composable screens. Backend services and feature-level components are also documented where applicable.

## Terminology

| User story term | Term used in the app | Meaning |
| --- | --- | --- |
| Entrant | Camper | A person who searches campsites, enters lotteries and books stays |
| Campsite owner | Owner / Hosting | A person or organization that lists campsites and manages lotteries |
| Admin | Admin | A person who moderates the application |
| Waiting list / waitlist | Lottery pool | The list of entrants participating in a lottery |
| Profile | Device profile | A user account identified by the device without a username or password |
| Rolling Lottery | Rolling Lottery | A lottery that can issue replacement invitations before a configured cutoff |
| CampMatch | CampMatch | Personalized campsite recommendations based on camper preferences |

---

## Users and roles

### User

| Responsibilities | Collaborators |
| --- | --- |
| - Store the Firebase anonymous authentication ID and device identity.<br>- Maintain the user's name, email, optional phone number and profile image URL.<br>- Recognize returning devices and retrieve existing profiles.<br>- Determine whether profile registration is complete.<br>- Maintain notification opt-out preferences.<br>- Store assigned roles and the currently active mode.<br>- Record the profile creation timestamp.<br>- Support profile editing and deletion.<br>- Associate the user with lottery entries, reservations, ratings and messages. | - Role<br>- Image<br>- Notification<br>- WaitlistEntry<br>- Reservation<br>- Rating<br>- Message<br>- UserRepository |

### Role (Enum: ENTRANT, OWNER, ADMIN)

| Responsibilities | Collaborators |
| --- | --- |
| - Define the roles available within the application.<br>- Identify the operations permitted for each role.<br>- Allow users with multiple roles to switch modes using the same profile (US 03.11.01).<br>- Avoid requiring separate user subclasses for each role. | - User<br>- CurrentUser<br>- ProfileViewModel |

### EntrantRole: Role.ENTRANT

| Responsibilities | Collaborators |
| --- | --- |
| - Identify the user as a camper.<br>- Permit searching and filtering campsites and scanning promotional QR codes.<br>- Permit joining and leaving lottery pools.<br>- Allow winning entrants to claim or decline reservations.<br>- Allow campsite selection from multi-campsite lotteries.<br>- Permit rolling lottery participation and standby withdrawal.<br>- Allow viewing, cancelling and exporting reservations.<br>- Allow campsite ratings and written reviews.<br>- Permit reservation-related communication with owners.<br>- Allow access to CampMatch preferences and application guidelines. | - User<br>- Campsite<br>- Lottery<br>- WaitlistEntry<br>- Reservation<br>- Rating<br>- Notification<br>- Message<br>- CamperPreferences |

### OwnerRole: Role.OWNER

| Responsibilities | Collaborators |
| --- | --- |
| - Identify the user as a campsite owner.<br>- Permit campsite registration and editing.<br>- Generate and share promotional QR codes.<br>- Create and manage single-campsite and multi-campsite lotteries.<br>- Invite other owners to participate in shared lotteries.<br>- Respond to lottery collaboration invitations.<br>- View enrolled entrants and automatic lottery draw results.<br>- Configure rolling lottery participation and cutoffs.<br>- View booked dates and active, past and cancelled reservations.<br>- Reject eligible reservations.<br>- Notify lottery entrants and view sent notification history.<br>- Communicate with entrants regarding reservations. | - User<br>- Campsite<br>- Lottery<br>- LotteryInvitation<br>- WaitlistEntry<br>- Reservation<br>- Notification<br>- Message |

### AdminRole: Role.ADMIN

| Responsibilities | Collaborators |
| --- | --- |
| - Identify the user as an administrator.<br>- Browse and remove campsites, profiles and uploaded images.<br>- Review reports involving owners who violate application policy.<br>- Remove offending owners or dismiss reports.<br>- Moderate campsite ratings and written reviews independently.<br>- Inspect notification and reservation-related message logs.<br>- Switch to other assigned roles using the same profile. | - User<br>- Campsite<br>- Image<br>- Report<br>- Rating<br>- Notification<br>- Message<br>- AdminRemoval |

---

## Campsites and availability

### Campsite

| Responsibilities | Collaborators |
| --- | --- |
| - Store its ID, owner ID, name, location and geographical coordinates.<br>- Maintain descriptions, amenities, tags, rules and cancellation policies.<br>- Store maximum occupancy and nightly price.<br>- Store the optional promotional image URL.<br>- Maintain available date ranges.<br>- Store average rating and rating count.<br>- Maintain the associated active lottery ID.<br>- Validate required fields through `validate()`.<br>- Support campsite search and filtering.<br>- Provide standardized tags for CampMatch recommendations.<br>- Maintain Rolling Lottery enrollment through `RollingLotteryConstants.TAG`.<br>- Provide summary and detailed campsite information.<br>- Provide the campsite identifier used by its promotional QR code. | - OwnerRole<br>- Availability<br>- Lottery<br>- QRCode<br>- Image<br>- Rating<br>- Reservation<br>- CampsiteRepository<br>- ImageRepository<br>- RollingLotteryConstants<br>- CampsiteMatcher |

### Availability

| Responsibilities | Collaborators |
| --- | --- |
| - Represent the date ranges during which a campsite is open.<br>- Convert availability ranges into individual calendar days using `availabilityToDays` and `daysToAvailability`.<br>- Require at least one available date before saving a campsite.<br>- Calculate booked days from active reservations through `bookedDayKeys`.<br>- Calculate remaining open dates through `openDayKeys`.<br>- Prevent booked dates from being closed during campsite editing.<br>- Exclude past dates through `upcomingDays`.<br>- Group consecutive dates for display through `consecutiveRuns` and `formatDayRuns`.<br>- Provide eligible booking dates to lottery winners. | - Campsite<br>- AvailabilityCalendar<br>- CampsiteFormFields<br>- Reservation<br>- Lottery<br>- BookedDatesViewModel<br>- ReserveDatesViewModel |

### QRCode

| Responsibilities | Collaborators |
| --- | --- |
| - Encode a unique link identifying a campsite.<br>- Provide a promotional QR code image that owners can save or share.<br>- Resolve scanned QR codes to their associated campsite.<br>- Identify invalid or unavailable campsite references. | - Campsite<br>- CampsiteQrCard<br>- CampsiteRepository<br>- QR Code Scanner |

---

## Lotteries

### Lottery

| Responsibilities | Collaborators |
| --- | --- |
| - Store its unique ID, primary owner ID and name.<br>- Maintain participating campsite IDs.<br>- Maintain collaborating owner IDs through `participantOwnerIds`.<br>- Determine owner participation through `includesOwner()`.<br>- Maintain registration opening and closing timestamps and the booking window.<br>- Store winner capacity and optional waitlist capacity.<br>- Maintain the collaboration lock through `collaborationLocked`.<br>- Maintain automatic draw states: `PENDING`, `DRAWING` and `COMPLETED`.<br>- Store selected winner IDs, entrant count at draw time and draw completion timestamp.<br>- Provide registration and draw information to lottery management screens.<br>- Store `rollingCutoffDaysBeforeBooking`, defaulting to two days.<br>- Calculate rolling lottery cutoffs and invitation expiration using `rollingCutoffMillis`, `isWithinRollingWindow` and `computeInviteExpiryMillis`. | - User<br>- Campsite<br>- LotteryInvitation<br>- LotteryRepository<br>- WaitlistEntry<br>- WaitlistRepository<br>- Reservation<br>- Notification<br>- Lottery draw (Cloud Function)<br>- RollingLotteryConstants |

### LotteryInvitation

| Responsibilities | Collaborators |
| --- | --- |
| - Represent an invitation to participate in a shared lottery (US 02.04.08).<br>- Store the associated lottery ID.<br>- Identify the inviting owner and invited owner.<br>- Maintain proposed campsite IDs and names.<br>- Maintain the proposed registration and booking periods.<br>- Track invitation status: `PENDING`, `ACCEPTED` or `DECLINED`. | - Lottery<br>- User<br>- Campsite<br>- LotteryCollaborationRepository<br>- LotterySharingViewModel |

---

## Lottery Feature (UI & Data)

### LotteryRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Define real-time observation of all lotteries, an owner's lotteries and individual lotteries.<br>- Retrieve individual lottery records.<br>- Define operations for creating, updating and deleting lotteries.<br>- Support removal of individual campsites from multi-campsite lotteries.<br>- Abstract lottery persistence from ViewModels and screens. | - Lottery<br>- Campsite<br>- FirestoreLotteryRepository<br>- HostingViewModel<br>- LotteryDetailsViewModel |

### FirestoreLotteryRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement `LotteryRepository` using Firebase Firestore.<br>- Persist lottery configurations and draw results.<br>- Stream lottery changes using snapshot listeners.<br>- Include shared lotteries when retrieving an owner's lotteries.<br>- Prevent invalid modifications to locked lotteries.<br>- Preserve collaboration information and draw results during updates.<br>- Manage campsite associations when lotteries are modified or removed. | - LotteryRepository<br>- Lottery<br>- Campsite<br>- Collections<br>- Firebase Firestore |

### LotteryCollaborationRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Observe incoming collaboration invitations through `observeIncoming()`.<br>- Observe invitations associated with a lottery through `observeForLottery()`.<br>- Define invitation creation through `invite()`.<br>- Define invitation acceptance and rejection through `respond()`. | - LotteryInvitation<br>- Lottery<br>- FirestoreLotteryCollaborationRepository<br>- LotterySharingViewModel |

### FirestoreLotteryCollaborationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Persist shared lottery invitations in Firestore.<br>- Validate proposed campsite participation.<br>- Prevent duplicate pending invitations.<br>- Lock lottery settings when collaboration invitations are issued.<br>- Ensure only the intended recipient can respond.<br>- Revalidate campsite eligibility when accepting invitations.<br>- Atomically associate accepted campsites and owners with shared lotteries.<br>- Persist acceptance or rejection results. | - LotteryCollaborationRepository<br>- LotteryInvitation<br>- Lottery<br>- Campsite<br>- User<br>- Firebase Firestore |

### LotterySharingViewModel / LotterySharingState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe incoming and outgoing collaboration invitations.<br>- Retrieve lottery, campsite and owner information.<br>- Identify eligible campsites belonging to other owners.<br>- Resolve owner names for display.<br>- Handle campsite selection and invitation submission.<br>- Process invitation acceptance and rejection.<br>- Expose loading, busy and error states. | - LotteryCollaborationRepository<br>- LotteryRepository<br>- CampsiteRepository<br>- UserRepository<br>- CurrentUser<br>- LotterySharingScreen |

### LotterySharingScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Present shared lottery collaboration opportunities.<br>- Group eligible campsites by their owners.<br>- Allow campsite selection and invitation submission.<br>- Display incoming invitations and proposed lottery periods.<br>- Allow owners to accept or decline valid invitations.<br>- Display pending, accepted, declined and expired invitation information. | - LotterySharingViewModel<br>- LotterySharingState<br>- LotteryInvitation<br>- Campsite<br>- Lottery |

### LotteryDetailsViewModel / LotteryDetailsUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe lottery information, participating campsites, entrants and collaboration invitations.<br>- Combine repository information into reactive UI state.<br>- Supply automatic draw results and winner information (US 02.04.06).<br>- Determine available actions for the current owner.<br>- Support permitted deletion of empty lotteries.<br>- Expose loading, deletion and error states. | - LotteryRepository<br>- CampsiteRepository<br>- WaitlistRepository<br>- LotteryCollaborationRepository<br>- CurrentUser<br>- LotteryDetailsScreen |

### LotteryDetailsScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display lottery settings, participating campsites and relevant dates.<br>- Display registration and draw lifecycle information.<br>- Present automatically selected winners and draw statistics.<br>- Display pending collaboration invitations.<br>- Indicate locked lottery settings.<br>- Provide navigation to lottery editing, sharing and entrant management. | - LotteryDetailsViewModel<br>- LotteryDetailsUiState<br>- Lottery<br>- WaitlistEntry<br>- LotteryInvitation<br>- LotterySharingScreen<br>- LotteryRoutes |

### Lottery Creation and Editing (LotteryDraft / LotteryFormViewModel / LotteryWizard / LotteryEditContent)

| Responsibilities | Collaborators |
| --- | --- |
| - Maintain editable lottery configuration fields.<br>- Allow selection of one or multiple eligible campsites.<br>- Validate registration dates, booking dates, winner capacity and waitlist capacity.<br>- Validate rolling lottery cutoff configuration.<br>- Save new or modified lotteries.<br>- Prevent prohibited modifications to locked lotteries.<br>- Present validation errors and operation results. | - Lottery<br>- Campsite<br>- LotteryRepository<br>- CampsiteRepository<br>- CurrentUser<br>- RollingLotteryConstants |

### Lottery draw (Firebase Cloud Function)

| Responsibilities | Collaborators |
| --- | --- |
| - Automatically execute scheduled lottery draws after registration closes (US 02.05.01).<br>- Identify lotteries eligible for drawing through `drawClosedLotteries()`.<br>- Randomly select eligible entrants without duplicates through `selectWinners()`.<br>- Select every eligible entrant when entrant count does not exceed winner capacity.<br>- Persist selected winner IDs before updating entrant outcomes through `drawLottery()`.<br>- Update waitlist entries to `WON` or `LOST`.<br>- Process large waitlists in transactional chunks.<br>- Preserve existing selections when resuming interrupted draws.<br>- Record draw completion and the associated timestamp.<br>- Provide persisted results for winner displays and notifications. | - Firebase Cloud Functions<br>- Firebase Cloud Scheduler<br>- Firebase Firestore<br>- Lottery<br>- WaitlistEntry<br>- WaitlistStatus<br>- LotteryResultNotifier |

---

## Reservations

### Reservation

| Responsibilities | Collaborators |
| --- | --- |
| - Store its document ID, entrant ID, campsite ID and optional lottery ID.<br>- Store stay dates, party size, total price and contact details.<br>- Record its creation timestamp.<br>- Maintain lifecycle status through `ReservationStatus`.<br>- Record campsite rules acceptance and `rulesAcceptedAt`.<br>- Validate required fields through `validate()`.<br>- Provide reservation information for cancellation and owner rejection.<br>- Provide information for booking confirmations, cancellation notifications and CSV exports.<br>- Associate reservation-related conversations with their participants. | - EntrantRole<br>- OwnerRole<br>- Campsite<br>- Availability<br>- ReservationStatus<br>- ReservationRepository<br>- WaitlistEntry<br>- Notification<br>- Message |

### Rating

| Responsibilities | Collaborators |
| --- | --- |
| - Associate a rating with its author and campsite.<br>- Store a numerical rating between one and five stars.<br>- Store an optional written review.<br>- Contribute to the campsite's average rating and rating count.<br>- Support editing ratings and reviews.<br>- Track whether a review was removed through `reviewRemoved`.<br>- Allow administrative removal of a written review without removing its numerical rating. | - User<br>- EntrantRole<br>- Campsite<br>- RatingRepository<br>- RatingLogic<br>- RatingSubmitter<br>- AdminRemoval |

---

## Communication and moderation

### Notification

| Responsibilities | Collaborators |
| --- | --- |
| - Store recipients, subject, message, notification type and timestamp.<br>- Represent lottery wins, losses, confirmations, cancellations, owner announcements and image removal.<br>- Store related reservation, campsite and lottery IDs.<br>- Maintain expiration status through `expired`.<br>- Store optional invitation deadlines through `expiresAt`.<br>- Provide reservation information for CSV confirmation exports.<br>- Supply data for entrant notifications, owner notification history and administrator logs. | - User<br>- Lottery<br>- Reservation<br>- OwnerRole<br>- AdminRole<br>- NotificationType<br>- WaitlistEntry<br>- NotificationRepository |

### NotificationType (Enum)

| Responsibilities | Collaborators |
| --- | --- |
| - Define notification categories: `RESERVE_CONFIRM`, `RESERVE_CANCEL`, `LOTTERY_SINGLE`, `LOTTERY_MULTI`, `LOTTERY_LOST`, `OWNER_MESSAGE` and `IMAGE_REMOVED`.<br>- Determine which notification cards and associated actions are displayed. | - Notification<br>- NotificationList<br>- NotificationLogViewModel |

### Message

| Responsibilities | Collaborators |
| --- | --- |
| - Store sender ID, recipient ID and associated reservation ID.<br>- Support communication in both directions between campsite owners and entrants.<br>- Store message content of up to 500 characters.<br>- Record the sending timestamp.<br>- Provide conversation history information.<br>- Provide read-only information for administrative message logs. | - User<br>- OwnerRole<br>- EntrantRole<br>- Reservation<br>- AdminRole<br>- MessageRepository |

### Image

| Responsibilities | Collaborators |
| --- | --- |
| - Store the uploader and stored file reference.<br>- Distinguish campsite promotional images from profile images.<br>- Support uploading, replacement and removal.<br>- Provide image information for administrative moderation.<br>- Support clearing references to administratively removed images.<br>- Associate image removal notifications with the uploader. | - User<br>- Campsite<br>- AdminRole<br>- ImageRepository<br>- AdminRemoval<br>- Notification |

### Report

| Responsibilities | Collaborators |
| --- | --- |
| - Represent evidence reviewed by administrators under US 03.07.01.<br>- Identify the reported owner and campsite.<br>- Store the report reason, policy violation and date.<br>- Maintain the number of campers reporting the same issue.<br>- Track whether the report is open, dismissed or resolved.<br>- Provide evidence for owner removal decisions. | - OwnerRole<br>- EntrantRole<br>- Campsite<br>- AdminRole<br>- ReportRepository<br>- ReportStatus |

---

## Waitlist Feature (UI & Data)

### WaitlistEntry

| Responsibilities | Collaborators |
| --- | --- |
| - Associate one entrant with a specific lottery.<br>- Store entrant ID, display name, registration timestamp and party size.<br>- Record campsite rules acceptance and `rulesAcceptedAt`.<br>- Validate required fields through `validate()`.<br>- Maintain the entrant's lifecycle status.<br>- Store rolling invitation deadlines through `inviteExpiresAt`.<br>- Record whether an invitation was claimed or declined.<br>- Support expiration and standby withdrawal through the waitlist management workflow. | - User<br>- Lottery<br>- WaitlistStatus<br>- Campsite<br>- Reservation<br>- WaitlistRepository |

### WaitlistRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Observe all lottery entries through `observeForLottery`.<br>- Observe an individual entrant through `observeEntry`.<br>- Retrieve entries and counts through `getEntry`, `getEntriesForLottery` and `getEntryCount`.<br>- Save validated entries.<br>- Remove entries through `deleteEntry` or `leaveWaitlist`.<br>- Update lifecycle statuses through `updateStatus`.<br>- Enforce party size, rules acceptance and capacity constraints through `joinWaitlist`.<br>- Support rolling draws, decline refills and invitation expiry through `drawNextReplacement`, `drawLotteryRound`, `autoRollOnDecline`, `reconcileExpiredInvites` and `expireOverdueInvites`. | - WaitlistEntry<br>- WaitlistStatus<br>- Lottery<br>- Notification<br>- WaitlistFullException<br>- RulesNotAcceptedException |

### FirestoreWaitlistRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement `WaitlistRepository` using Firestore.<br>- Store entries under `lotteries/{lotteryId}/entries/{userId}`.<br>- Stream real-time entry updates using snapshot listeners and callback flows.<br>- Remove listeners when observation ends.<br>- Sort entrants chronologically by registration timestamp.<br>- Enforce capacity and campsite rules acceptance.<br>- Update entry statuses and process voluntary withdrawal.<br>- Run rolling lottery replacement draws and decline refills.<br>- Reconcile expired invitations before the rolling cutoff.<br>- Prioritize `WAITING` entrants with random fallback to eligible `LOST` entries.<br>- Assign invitation deadlines and issue deduplicated notifications while respecting notification opt-out preferences. | - WaitlistRepository<br>- WaitlistEntry<br>- WaitlistStatus<br>- Lottery<br>- Notification<br>- Firebase Firestore<br>- WaitlistFullException<br>- RulesNotAcceptedException |

### FakeWaitlistRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement `WaitlistRepository` in memory using sample entries.<br>- Simulate real-time updates through `MutableStateFlow`.<br>- Support joining, leaving, validation and status changes.<br>- Simulate rolling draws, decline refills and invitation expiry.<br>- Expose configurable failures for testing. | - WaitlistRepository<br>- WaitlistEntry<br>- WaitlistStatus<br>- Lottery<br>- Notification<br>- TestWaitlistEntries |

### WaitlistExceptions (Domain Errors)

| Responsibilities | Collaborators |
| --- | --- |
| - Define typed exceptions for waitlist constraint violations.<br>- `WaitlistFullException`: indicate that lottery capacity has been reached.<br>- `RulesNotAcceptedException`: indicate that mandatory campsite rules were not accepted. | - WaitlistRepository<br>- FirestoreWaitlistRepository<br>- FakeWaitlistRepository<br>- WaitlistViewModel |

### WaitlistStatus (Enum)

| Responsibilities | Collaborators |
| --- | --- |
| - `WAITING`: entrant is waiting for the draw.<br>- `WON`: entrant has received a booking invitation.<br>- `LOST`: entrant was not selected.<br>- `DECLINED`: entrant declined a booking invitation.<br>- `RESERVED`: entrant successfully completed a reservation. | - WaitlistEntry<br>- WaitlistRepository<br>- WaitlistViewModel |

### WaitlistUiState (Sealed State Hierarchy)

| Responsibilities | Collaborators |
| --- | --- |
| - Represent `Loading`, `NotWaitlisted`, `Waitlisted`, `Success` and `Error` states.<br>- Maintain lottery information, entrant records and entry counts.<br>- Maintain capacity and campsite rules acceptance information.<br>- Provide user-facing errors and operation outcomes. | - WaitlistEntry<br>- Lottery<br>- Campsite<br>- WaitlistViewModel |

### WaitlistViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Observe the active lottery, campsite and entrant records.<br>- Resolve the current entrant's identity and display name.<br>- Expose reactive UI state and entrant lists.<br>- Manage campsite rules agreement.<br>- Validate registration windows, capacity and enrollment eligibility.<br>- Handle joining and leaving through `joinWaitlist()` and `leaveWaitlist()`.<br>- Handle declining invitations through `declineWin()`.<br>- Trigger overdue invitation reconciliation through `expireOverdueInvites`.<br>- Convert domain errors into user-facing messages.<br>- Provide refresh and error dismissal actions. | - WaitlistRepository<br>- LotteryRepository<br>- CampsiteRepository<br>- UserRepository<br>- CurrentUser<br>- RegistrationWindow<br>- WaitlistUiState<br>- WaitlistEntry |

### WaitlistScreen / LotteryWaitlistScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Present lottery participation information.<br>- Connect navigation arguments to `WaitlistViewModel`.<br>- Display campsite rules and lottery participation controls.<br>- Restrict entrant roster access to lottery owners and participating collaborators.<br>- Route winning entrants to campsite selection or date reservation.<br>- Display rolling lottery badges and cutoff dates.<br>- Provide navigation to entrant inspection and previous screens. | - WaitlistViewModel<br>- WaitlistUiState<br>- WaitlistRoutes<br>- JoinLotterySection<br>- RulesAgreementSection<br>- RollingLotteryBadge<br>- WaitlistEntrantsScreen<br>- TrailsTopBar |

### WaitlistEntrantsScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Present real-time lottery entrant information (US 02.09.01, US 02.11.01).<br>- Display entrant count, winner capacity and registration dates.<br>- Present entrants in chronological order with names, party sizes and registration dates.<br>- Provide access to owner notification composition.<br>- Display empty and error states. | - WaitlistViewModel<br>- WaitlistEntry<br>- Lottery<br>- Campsite<br>- ComposeNotificationViewModel<br>- TrailsTopBar |

### JoinLotterySection

| Responsibilities | Collaborators |
| --- | --- |
| - Present reusable joining, leaving, claiming and declining controls.<br>- Require campsite rules acceptance before joining.<br>- Display registration availability and capacity warnings.<br>- Display controls according to the current `WaitlistStatus`.<br>- Present winning, declined and confirmed reservation states.<br>- Display operation errors. | - WaitlistUiState<br>- WaitlistEntry<br>- WaitlistStatus<br>- WaitlistViewModel<br>- RegistrationWindow |

### RulesAgreementSection

| Responsibilities | Collaborators |
| --- | --- |
| - Display campsite rules, quiet hours and cancellation policies.<br>- Provide the mandatory rules acknowledgment checkbox.<br>- Communicate agreement changes to the controlling ViewModel.<br>- Prevent joining or confirming a reservation without rules acceptance. | - Campsite<br>- WaitlistViewModel<br>- ConfirmReservationScreen |

### WaitlistRoutes / waitlistGraph

| Responsibilities | Collaborators |
| --- | --- |
| - Define routes for waitlist participation, entrant inspection, campsite selection, date reservation and booking confirmation.<br>- Provide argument-safe route builders.<br>- Register composable destinations and parse navigation parameters. | - WaitlistScreen<br>- LotteryWaitlistScreen<br>- WaitlistEntrantsScreen<br>- SelectCampsiteScreen<br>- ReserveDatesScreen<br>- ConfirmReservationScreen |

---

## Booking & Reservation Feature (UI & Data)

### ReservationStatus (Enum)

| Responsibilities | Collaborators |
| --- | --- |
| - `ACTIVE`: reservation is confirmed.<br>- `CANCELLED`: reservation was cancelled.<br>- `REJECTED`: reservation was rejected or revoked.<br>- Provide standardized lifecycle values for reservation management. | - Reservation<br>- ReservationRepository |

### ReservationRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Observe reservations for a campsite through `observeForCampsite`.<br>- Observe reservations for a user through `observeForUser`.<br>- Retrieve individual reservations through `getById`.<br>- Save new or updated reservations.<br>- Update lifecycle status through `updateStatus`.<br>- Permanently remove reservations through `delete`. | - Reservation<br>- ReservationStatus<br>- FirestoreReservationRepository<br>- FakeReservationRepository |

### FirestoreReservationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement `ReservationRepository` using the Firestore `reservations` collection.<br>- Initialize Firestore lazily for test compatibility.<br>- Stream campsite and user reservations using snapshot listeners.<br>- Remove listeners when observation ends.<br>- Generate document IDs and persist reservation updates.<br>- Update reservation statuses and delete documents.<br>- Handle Firestore failures gracefully. | - ReservationRepository<br>- Reservation<br>- ReservationStatus<br>- Collections<br>- Firebase Firestore |

### FakeReservationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement `ReservationRepository` in memory using sample reservations.<br>- Simulate reactive observations, lookups, saving and deletion.<br>- Support reservation status changes.<br>- Expose configurable failures for testing. | - ReservationRepository<br>- Reservation<br>- ReservationStatus<br>- TestReservations |

### SelectCampsiteViewModel / SelectCampsiteUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Manage campsite selection for multi-campsite lottery winners.<br>- Prevent duplicate reservations from the same lottery invitation.<br>- Load participating campsites from `Lottery.campsiteIds`.<br>- Observe camper preferences.<br>- Calculate CampMatch compatibility scores through `CampsiteMatcher.calculateMatch`.<br>- Expose campsite selection, loading, error and retry states. | - LotteryRepository<br>- CampsiteRepository<br>- ReservationRepository<br>- PreferencesRepository<br>- CampsiteMatcher<br>- CurrentUser<br>- SelectCampsiteScreen |

### SelectCampsiteScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display available campsite alternatives from multi-campsite lotteries.<br>- Present campsite images, names, locations, occupancy and prices.<br>- Display personalized `MatchScoreBadge` values.<br>- Handle loading and expired invitation errors.<br>- Navigate to date selection for the chosen campsite. | - SelectCampsiteViewModel<br>- SelectCampsiteUiState<br>- MatchScoreBadge<br>- TrailsTopBar<br>- WaitlistRoutes |

### ReserveDatesViewModel / ReserveDatesUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Compute available dates using campsite availability and the lottery booking window.<br>- Exclude past dates and conflicting reservations.<br>- Reconcile expired invitations through `expireOverdueInvites`.<br>- Check `inviteExpiresAt` and existing reservations.<br>- Expose invitation expiry and deadline information.<br>- Prefill entrant contact details.<br>- Manage guest counts within campsite occupancy limits.<br>- Support contiguous date-range selection.<br>- Handle declining invitations and updating waitlist and notification states. | - LotteryRepository<br>- CampsiteRepository<br>- ReservationRepository<br>- WaitlistRepository<br>- UserRepository<br>- CurrentUser<br>- ReserveDatesScreen |

### ReserveDatesScreen / WinnerAvailabilityCalendar

| Responsibilities | Collaborators |
| --- | --- |
| - Display entrant contact fields and guest count controls.<br>- Display available, selected and booked calendar dates.<br>- Present invitation expiry warnings and rolling lottery deadlines.<br>- Display reservation conflict information.<br>- Navigate to reservation confirmation.<br>- Confirm declining a lottery invitation before processing it. | - ReserveDatesViewModel<br>- ReserveDatesUiState<br>- TrailsTopBar<br>- WaitlistRoutes |

### ConfirmReservationScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display campsite information and the final booking summary.<br>- Calculate total price from stay duration and nightly price.<br>- Present campsite rules and cancellation policies.<br>- Require rules acceptance.<br>- Validate overlapping active reservations.<br>- Persist confirmed reservations.<br>- Update the associated waitlist entry to `RESERVED`.<br>- Mark the lottery win notification as expired or no longer actionable.<br>- Return to the notifications or reservations list after confirmation. | - CampsiteRepository<br>- ReservationRepository<br>- WaitlistRepository<br>- RulesAgreementSection<br>- Reservation<br>- WaitlistStatus<br>- CurrentUser<br>- TrailsTopBar |

### ReservationList / ReservationViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve reservations belonging to the current user.<br>- Categorize reservations into active and past stays.<br>- Resolve campsite names, images and reservation details.<br>- Allow eligible reservation cancellations.<br>- Generate cancellation notifications.<br>- Export reservations as CSV files.<br>- Format reservation timestamps and stay dates.<br>- Provide access to reservation-related messaging.<br>- Display empty reservation states. | - AppContainer<br>- ReservationRepository<br>- Campsite<br>- Reservation<br>- ReservationStatus<br>- NotificationList<br>- MessageRepository<br>- TrailsTopBar<br>- ShellEmptyState |

### FirebaseTestSeeder

| Responsibilities | Collaborators |
| --- | --- |
| - Seed Firestore with sample campsites, lotteries, entrants and reservations.<br>- Support single-campsite and multi-campsite win scenarios.<br>- Support lottery loss and rolling lottery standby scenarios.<br>- Configure rolling invitation deadlines for testing.<br>- Seed relevant notifications and waitlist entries.<br>- Purge stale sample records before reseeding.<br>- Provide `cleanAll()` to remove seeded data. | - Firebase Firestore<br>- Collections<br>- Lottery<br>- WaitlistEntry<br>- Notification<br>- Reservation<br>- RollingLotteryConstants<br>- TestUsers |

---

## Notification Features (UI & Data)

### NotificationRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Observe notifications through `observeForUser` and `observeAll`.<br>- Retrieve loaded notifications through `getNotif`.<br>- Send notifications through `sendNotif`.<br>- Prevent duplicate delivery through `sendOnce`.<br>- Check existing confirmation and cancellation notifications through `checkNotif` and `checkCancelledNotif`. | - Notification<br>- NotificationType<br>- Reservation<br>- FirestoreNotificationRepository<br>- FakeNotificationRepository |

### FakeNotificationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement notification persistence in memory.<br>- Provide sample notifications for testing.<br>- Simulate live notification updates.<br>- Support deduplicated sending, notification opt-out checks and reservation notification checks. | - NotificationRepository<br>- Notification<br>- NotificationType<br>- Reservation |

### FirestoreNotificationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Persist notifications using the Firestore `notifications` collection.<br>- Stream notifications for individual users or administrators.<br>- Respect user notification opt-out preferences.<br>- Support idempotent `sendOnce` operations.<br>- Check for existing booking confirmation and cancellation notifications. | - NotificationRepository<br>- Notification<br>- NotificationType<br>- Reservation<br>- Collections<br>- Firebase Firestore |

### NotificationList / NotificationViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve and display notifications for the current user.<br>- Render cards according to notification type.<br>- Display reservation confirmations and cancellations.<br>- Display lottery win and loss notifications.<br>- Present invitation deadlines and disable expired claim actions.<br>- Observe rolling standby entries and provide withdrawal controls.<br>- Keep eligible standby entrants in the pool by default.<br>- Format reservation dates and stay durations.<br>- Route users to relevant reservation screens. | - AppContainer<br>- Campsite<br>- Notification<br>- NotificationType<br>- ReservationList<br>- WaitlistRepository<br>- WaitlistEntry |

### LotteryResultNotifier

| Responsibilities | Collaborators |
| --- | --- |
| - Generate notifications after draw results are persisted.<br>- Distinguish winning and losing entrants (US 01.03.01, US 01.03.02).<br>- Distinguish single-campsite and multi-campsite invitations.<br>- Attach rolling invitation deadlines.<br>- Distinguish rolling standby notifications from final losses.<br>- Send results once per lottery and user using stable notification keys.<br>- Synchronize missing results when the notifications tab opens. | - WaitlistRepository<br>- LotteryRepository<br>- NotificationRepository<br>- WaitlistEntry<br>- CampsiteRepository<br>- UserRepository<br>- RollingLotteryConstants<br>- Lottery draw (Cloud Function) |

### NotificationsTabViewModel / NotificationsUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe notifications for the current user.<br>- Request missing result notifications through `LotteryResultNotifier`.<br>- Expose loading, loaded and error states.<br>- Provide retry functionality. | - NotificationRepository<br>- LotteryResultNotifier<br>- CurrentUser<br>- NotificationsScreen |

---

## Owner Notifications Feature (UI & Data)

### SentNotification / SentRecipient

| Responsibilities | Collaborators |
| --- | --- |
| - Store owner-generated lottery notifications.<br>- Maintain owner ID, lottery ID, campsite name, subject, message and sending time.<br>- Preserve the recipient IDs, names and party sizes as they were when the notification was sent. | - OwnerRole<br>- Lottery<br>- Notification<br>- SentNotificationRepository |

### SentNotificationRepository / FirestoreSentNotificationRepository / FakeSentNotificationRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Save sent notification records.<br>- Observe an owner's notification history in reverse chronological order.<br>- Retrieve individual sent notifications.<br>- Persist records through the `sentNotifications` Firestore collection.<br>- Provide an in-memory implementation for testing. | - SentNotification<br>- SentRecipient<br>- OwnerNotifyContainer<br>- Firebase Firestore |

### ComposeNotificationViewModel / ComposeUiState / NotifyForm

| Responsibilities | Collaborators |
| --- | --- |
| - Load the selected lottery and its enrolled entrants.<br>- Maintain subject and message fields.<br>- Require non-empty subject and message, with a 500-character message limit.<br>- Send `OWNER_MESSAGE` notifications to eligible recipients.<br>- Respect notification opt-out preferences.<br>- Save the sent notification record.<br>- Expose sending, success and failure states (US 02.10.01). | - LotteryRepository<br>- CampsiteRepository<br>- WaitlistRepository<br>- NotificationRepository<br>- SentNotificationRepository<br>- CurrentUser |

### SentNotificationsViewModel / SentNotificationDetailsViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve notifications sent by the current owner (US 02.10.02).<br>- Sort sent notifications newest first.<br>- Filter notifications by lottery.<br>- Retrieve full notification content and recipient information. | - SentNotificationRepository<br>- CurrentUser<br>- SentNotificationsScreen |

### Owner notification screens

| Responsibilities | Collaborators |
| --- | --- |
| - Display notification composition fields and recipient counts.<br>- Present subject, message and character counter.<br>- Display successful sending confirmation.<br>- Display notification history and individual notification details.<br>- Provide navigation from the owner's entrant roster. | - ComposeNotificationViewModel<br>- SentNotificationsViewModel<br>- SentNotificationDetailsViewModel<br>- OwnerNotifyRoutes<br>- WaitlistEntrantsScreen<br>- TrailsTopBar |

---

## Campsite Feature (UI & Data)

### CampsiteRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Define real-time observation of all campsites, owner campsites and individual campsites.<br>- Retrieve individual campsite records.<br>- Save new or modified campsites.<br>- Delete campsites.<br>- Abstract campsite persistence from UI components. | - Campsite<br>- FakeCampsiteRepository<br>- FirestoreCampsiteRepository |

### FirestoreCampsiteRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement campsite persistence using the Firestore `campsites` collection.<br>- Stream updates using snapshot listeners and callback flows.<br>- Remove listeners on cancellation.<br>- Query campsites by owner ID.<br>- Create, update and delete campsite documents.<br>- Initialize Firebase lazily for unit testing.<br>- Handle Firestore errors without crashing the application. | - CampsiteRepository<br>- CampsiteDocument<br>- Campsite<br>- Firebase Firestore |

### CampsiteDocument (Firestore Mapping)

| Responsibilities | Collaborators |
| --- | --- |
| - Convert campsite models to Firestore maps.<br>- Use the Firestore document ID as the campsite identifier.<br>- Convert availability into start/end timestamp ranges.<br>- Reconstruct campsite models using appropriate defaults for missing fields. | - Campsite<br>- FirestoreCampsiteRepository |

### FakeCampsiteRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement campsite persistence in memory.<br>- Provide sample campsites for development and testing.<br>- Assign identifiers to new campsites.<br>- Support editing and deleting campsite records. | - CampsiteRepository<br>- Campsite<br>- TestCampsites |

### AppContainer

| Responsibilities | Collaborators |
| --- | --- |
| - Provide shared repository instances throughout the application.<br>- Select fake or production repository implementations centrally.<br>- Provide access to lottery collaboration repositories.<br>- Provide persistent local CampMatch preferences.<br>- Reduce direct dependency on Firebase from UI components. | - CampsiteRepository<br>- LotteryRepository<br>- LotteryCollaborationRepository<br>- WaitlistRepository<br>- ReservationRepository<br>- UserRepository<br>- PreferencesRepository<br>- LocalPreferencesRepository |

### HostingViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Observe campsites belonging to the current owner.<br>- Observe lotteries created by or shared with the owner.<br>- Filter campsites by name or location.<br>- Identify campsites participating in active lotteries.<br>- Expose reactive hosting state and lottery counts. | - CampsiteRepository<br>- LotteryRepository<br>- CurrentUser<br>- HostingScreen |

### CampsiteFormViewModel / CampsiteFormFields

| Responsibilities | Collaborators |
| --- | --- |
| - Maintain campsite registration and editing form data.<br>- Prefill fields from existing campsite records.<br>- Manage descriptions, tags and available dates.<br>- Upload selected images and remove replaced images.<br>- Observe reservations and prevent closing booked dates.<br>- Validate campsite data and provide field-specific errors.<br>- Persist validated campsite records.<br>- Report successful saves and failures. | - CampsiteRepository<br>- ImageRepository<br>- ReservationRepository<br>- Campsite<br>- Availability<br>- ImagePicker<br>- CampsiteFormScreen |

### OwnerCampsiteViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Observe campsite, lottery and reservation information.<br>- Provide the owner's campsite details.<br>- Format location, availability and rating information.<br>- Provide booked dates for read-only calendar display.<br>- Expose loading, not-found and loaded states. | - CampsiteRepository<br>- LotteryRepository<br>- ReservationRepository<br>- Availability<br>- OwnerCampsiteScreen |

### CampsiteMap

| Responsibilities | Collaborators |
| --- | --- |
| - Display campsite coordinates on a map using osmdroid and MapTiler.<br>- Allow owners to place or move campsite location pins.<br>- Construct tile URLs and display required attribution. | - Campsite<br>- CampsiteFormScreen<br>- OwnerCampsiteScreen<br>- MapTiler |

### AvailabilityCalendar

| Responsibilities | Collaborators |
| --- | --- |
| - Present monthly campsite availability.<br>- Allow owners to mark dates open or closed.<br>- Support navigation between months.<br>- Display booked days in red and prevent their modification.<br>- Disable past dates.<br>- Display available and booked date counts.<br>- Support read-only availability display. | - Availability<br>- CampsiteFormScreen<br>- OwnerCampsiteScreen<br>- BookedDatesScreen |

### Campsite screens (Hosting, Form, Owner details)

| Responsibilities | Collaborators |
| --- | --- |
| - Present owner campsites and associated lotteries.<br>- Display campsite registration and editing forms.<br>- Provide map location and image selection controls.<br>- Display campsite availability, ratings and details.<br>- Present promotional QR codes.<br>- Provide access to lottery management, booked dates and reservations. | - HostingViewModel<br>- CampsiteFormViewModel<br>- OwnerCampsiteViewModel<br>- CampsiteMap<br>- AvailabilityCalendar<br>- ImagePicker<br>- CampsiteQrCard<br>- BookedDatesScreen<br>- OwnerReservationsScreen |

### BookedDatesViewModel / BookedDatesUiState / BookedDatesScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Observe campsite reservation information.<br>- Calculate booked dates from active reservations (US 02.06.01).<br>- Distinguish booked, open and unavailable dates.<br>- Present the booked dates calendar.<br>- Support month navigation and loading states. | - CampsiteRepository<br>- ReservationRepository<br>- Reservation<br>- ReservationStatus<br>- Availability<br>- AvailabilityCalendar |

### OwnerReservationsViewModel / OwnerReservationsUiState / OwnerReservationsScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Observe reservations associated with the owner's campsite.<br>- Categorize reservations into active, past and cancelled groups (US 02.07.01–02.07.03).<br>- Resolve entrant information.<br>- Display reservation summaries and lifecycle statuses.<br>- Navigate to individual reservation details.<br>- Display loading and empty states. | - ReservationRepository<br>- CampsiteRepository<br>- UserRepository<br>- Reservation<br>- ReservationStatus<br>- ReservationDetailsScreen |

### ReservationDetailsViewModel / ReservationDetailsUiState / ReservationDetailsScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve individual reservation and entrant information.<br>- Display stay dates, contact details, party size and booking price.<br>- Display reservation lifecycle status.<br>- Allow owners to reject eligible reservations (US 02.08.01).<br>- Require confirmation before rejection.<br>- Persist reservation status changes.<br>- Support notifying affected entrants.<br>- Provide access to reservation-related communication. | - ReservationRepository<br>- NotificationRepository<br>- UserRepository<br>- CampsiteRepository<br>- Reservation<br>- ReservationStatus<br>- MessageRepository |

### ImageRepository / FirebaseImageRepository / FakeImageRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Define image uploading and removal operations.<br>- Store campsite and profile images in Firebase Storage.<br>- Return image URLs for persistence.<br>- Support image replacement and deletion.<br>- Abstract image storage from profile and campsite features.<br>- Provide an in-memory implementation for testing. | - Image<br>- Firebase Storage<br>- CampsiteFormViewModel<br>- ProfileViewModel<br>- AdminRemoval<br>- ImageFolder |

### ImagePicker (rememberImagePicker)

| Responsibilities | Collaborators |
| --- | --- |
| - Provide reusable image selection functionality.<br>- Allow selecting campsite promotional images and profile images.<br>- Preview selected images.<br>- Communicate image selection and removal events to the controlling screen. | - ImageRepository<br>- CampsiteFormViewModel<br>- ProfileViewModel<br>- CampsiteFormScreen<br>- Profile screens |

---

## QR Code and Discovery Feature (UI & Data)

### CampsiteQrCard

| Responsibilities | Collaborators |
| --- | --- |
| - Generate a promotional QR code associated with a campsite (US 02.02.01).<br>- Encode a unique campsite link or identifier.<br>- Present the generated QR code to the owner.<br>- Support sharing or saving the promotional code. | - QRCode<br>- Campsite<br>- OwnerCampsiteScreen |

### QR Code Scanner (Feature)

| Responsibilities | Collaborators |
| --- | --- |
| - Scan campsite promotional QR codes (US 01.12.01).<br>- Decode and validate campsite identifiers.<br>- Resolve scanned campsite references.<br>- Navigate to the corresponding campsite details screen.<br>- Handle camera permissions and invalid QR codes. | - QRCode<br>- CampsiteRepository<br>- CampsiteDetailsScreen<br>- BrowseScreen |

### BrowseViewModel / BrowseUiState / BrowseScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Observe available campsite records.<br>- Maintain campsite search queries and filters.<br>- Filter by campsite name, location, availability and occupancy.<br>- Observe camper preferences.<br>- Calculate personalized CampMatch compatibility scores.<br>- Support campsite ordering using matching information.<br>- Present campsite summary cards.<br>- Provide navigation to campsite details and QR scanning.<br>- Display loading, empty and error states. | - CampsiteRepository<br>- PreferencesRepository<br>- CampsiteMatcher<br>- Campsite<br>- CampsiteSummaryCard<br>- CampsiteDetailsScreen<br>- CampMatchBanner |

### CampsiteDetailsScreen / CampsiteSummaryCard

| Responsibilities | Collaborators |
| --- | --- |
| - Display campsite names, images, locations, ratings and pricing.<br>- Present detailed descriptions, rules, availability and amenities.<br>- Display CampMatch compatibility information.<br>- Display lottery registration and participation controls.<br>- Present campsite ratings and reviews.<br>- Provide access to lottery participation and campsite details. | - Campsite<br>- Lottery<br>- WaitlistViewModel<br>- JoinLotterySection<br>- RulesAgreementSection<br>- RatingSection<br>- MatchScoreBadge<br>- RollingLotteryBadge |

---

## Messaging Feature (UI & Data)

### MessageRepository / FirestoreMessageRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Define operations for sending reservation-related messages.<br>- Persist sender, recipient, reservation, message content and timestamp.<br>- Retrieve reservation conversation histories.<br>- Provide message records for authorized reservation participants.<br>- Provide message records for administrative logs. | - Message<br>- User<br>- Reservation<br>- Firebase Firestore |

### Reservation Messaging (Feature)

| Responsibilities | Collaborators |
| --- | --- |
| - Allow campsite owners to message entrants regarding reservations (US 02.12.01).<br>- Allow entrants to message campsite owners regarding reservations (US 01.14.01).<br>- Resolve participant names and reservation information.<br>- Maintain message composition state.<br>- Validate message content.<br>- Display conversation histories.<br>- Submit messages through the repository.<br>- Present loading and error states. | - MessageRepository<br>- ReservationRepository<br>- UserRepository<br>- CurrentUser<br>- Message<br>- Reservation |

### MessagingRoutes (Navigation)

| Responsibilities | Collaborators |
| --- | --- |
| - Define navigation destinations for reservation-related conversations.<br>- Provide route arguments identifying reservations and participants.<br>- Connect reservation details and messaging screens. | - Reservation<br>- Message<br>- ReservationList<br>- ReservationDetailsScreen<br>- Messaging screens |

### Admin Message Logs (Feature)

| Responsibilities | Collaborators |
| --- | --- |
| - Provide administrators access to reservation-related message logs (US 03.12.01).<br>- Display sender, recipient, reservation, content and sending timestamp.<br>- Present read-only message information.<br>- Prevent modification of conversation contents through the administrative log. | - MessageRepository<br>- UserRepository<br>- ReservationRepository<br>- Message<br>- AdminRole |

---

## Identity, Profile & Roles Feature (UI & Data)

### CurrentUser

| Responsibilities | Collaborators |
| --- | --- |
| - Provide the current user's device identity.<br>- Identify the active user throughout the application.<br>- Allow repositories and ViewModels to access the same user identity. | - DeviceIdProvider<br>- UserRepository<br>- IdentityViewModel<br>- ProfileViewModel |

### DeviceIdProvider / FixedDeviceIdProvider / FirebaseDeviceIdProvider

| Responsibilities | Collaborators |
| --- | --- |
| - Abstract device identity retrieval.<br>- Obtain identity through Firebase anonymous authentication.<br>- Provide a fixed identity for tests and previews.<br>- Support returning device recognition without username or password authentication. | - CurrentUser<br>- Firebase Authentication<br>- IdentityViewModel |

### UserRepository (Interface)

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve and observe user profiles.<br>- Create, update and delete profiles.<br>- Support contact information updates.<br>- Support profile image updates.<br>- Support notification preference changes.<br>- Preserve assigned roles during profile edits.<br>- Change the active mode to an assigned role. | - User<br>- Role<br>- FakeUserRepository<br>- FirestoreUserRepository<br>- ProfileViewModel |

### FirestoreUserRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Implement profile persistence using the Firestore `users` collection.<br>- Identify user documents through their device identities.<br>- Stream live user profile information.<br>- Persist contact details, profile image URLs and notification preferences.<br>- Preserve unrelated fields during updates.<br>- Support profile deletion and active mode changes. | - UserRepository<br>- User<br>- Role<br>- Collections<br>- Firebase Firestore |

### FakeUserRepository / TestUsers

| Responsibilities | Collaborators |
| --- | --- |
| - Provide an in-memory implementation of user profile storage.<br>- Supply representative entrant, owner and administrator profiles.<br>- Simulate profile registration, editing, deletion and role switching.<br>- Support development and automated tests. | - UserRepository<br>- User<br>- Role<br>- CurrentUser |

### IdentityViewModel / IdentityGate

| Responsibilities | Collaborators |
| --- | --- |
| - Resolve the current device identity.<br>- Determine whether an existing profile is registered.<br>- Recognize returning users.<br>- Direct users to profile registration or the application shell.<br>- Prevent incomplete profiles from accessing registered-user functionality. | - CurrentUser<br>- DeviceIdProvider<br>- UserRepository<br>- User<br>- TrailsApp |

### ProfileUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Represent loading, missing profile, loaded, deleted and error states.<br>- Maintain editable contact fields and validation information.<br>- Maintain profile image selection state.<br>- Represent notification preferences.<br>- Track profile saving, deletion and role switching. | - User<br>- Role<br>- ProfileViewModel<br>- ImagePicker |

### ProfileViewModel

| Responsibilities | Collaborators |
| --- | --- |
| - Observe the current user profile.<br>- Validate and save contact information.<br>- Support profile image addition, replacement and removal (US 01.08.02).<br>- Coordinate image uploads and profile image reference updates.<br>- Support notification opt-out preferences (US 01.10.01).<br>- Coordinate profile deletion and associated waitlist cleanup.<br>- Allow switching between assigned roles.<br>- Expose reactive profile and operation states. | - UserRepository<br>- LotteryRepository<br>- WaitlistRepository<br>- ImageRepository<br>- CurrentUser<br>- ProfileUiState |

### Profile screens

| Responsibilities | Collaborators |
| --- | --- |
| - Present sign-up, signed-in and returning device screens.<br>- Display and edit profile contact information.<br>- Allow adding, replacing and removing profile images.<br>- Present notification preference controls.<br>- Confirm profile deletion.<br>- Provide access to mode switching and application guidelines.<br>- Present successful profile deletion information. | - ProfileViewModel<br>- ProfileUiState<br>- CurrentUser<br>- ImagePicker<br>- ModePill |

### ModePill / ChooseModeScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display the current active role.<br>- Present roles assigned to the current user.<br>- Allow switching between camper, owner and administrator modes.<br>- Preserve the same profile and identity while switching roles. | - User<br>- Role<br>- ProfileViewModel<br>- CurrentUser<br>- TrailsApp |

### NotificationSetting / NotificationSettingRow / NotificationSettingContent

| Responsibilities | Collaborators |
| --- | --- |
| - Display the current notification preference.<br>- Allow the user to opt out of notifications.<br>- Communicate preference changes to profile management.<br>- Persist the updated preference through the user repository. | - User<br>- ProfileViewModel<br>- UserRepository<br>- NotificationRepository |

---

## Admin Moderation Feature (UI & Data)

### AdminRemoval

| Responsibilities | Collaborators |
| --- | --- |
| - Coordinate administrator removal of campsites, profiles and owners.<br>- Remove associated campsite, lottery, waitlist and reservation records as required by the moderation workflow.<br>- Remove inappropriate uploaded images and clear associated references.<br>- Support notification of affected image uploaders.<br>- Remove written reviews independently of numerical ratings.<br>- Coordinate campsite rating aggregate updates after moderation.<br>- Provide successful removal or failure outcomes. | - CampsiteRepository<br>- LotteryRepository<br>- WaitlistRepository<br>- ReservationRepository<br>- UserRepository<br>- ImageRepository<br>- RatingRepository<br>- NotificationRepository<br>- ReportRepository |

### AdminHomeViewModel / AdminHomeUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Provide administrative dashboard information.<br>- Present moderation categories and relevant counts.<br>- Observe administrative data.<br>- Expose loading and error states. | - CampsiteRepository<br>- UserRepository<br>- ReportRepository<br>- AdminRole |

### AdminCampsitesViewModel / AdminCampsitesUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe all campsite records.<br>- Provide campsite browsing and filtering.<br>- Resolve owner and campsite summary information.<br>- Expose campsite list and loading states. | - CampsiteRepository<br>- UserRepository<br>- Campsite<br>- AdminCampsiteViewModel |

### AdminCampsiteViewModel / AdminCampsiteUiState / AdminRatingsUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve campsite and owner details.<br>- Display campsite information and associated ratings.<br>- Coordinate campsite removal.<br>- Support moderation of numerical ratings and written reviews.<br>- Update rating aggregates when necessary.<br>- Expose confirmation, removal and error states. | - CampsiteRepository<br>- UserRepository<br>- RatingRepository<br>- RatingLogic<br>- AdminRemoval<br>- Campsite<br>- Rating |

### AdminProfilesViewModel / AdminProfilesUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve user profiles for administrative browsing.<br>- Display profile names, roles and contact information.<br>- Support filtering and selecting profiles.<br>- Expose loading and empty states. | - UserRepository<br>- User<br>- Role<br>- AdminProfileViewModel |

### AdminProfileViewModel / AdminProfileUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve the selected user profile.<br>- Display profile information and assigned roles.<br>- Coordinate administrator profile removal.<br>- Provide confirmation and operation feedback. | - UserRepository<br>- User<br>- AdminRemoval<br>- Role |

### Admin screens / AdminRemoveDialog

| Responsibilities | Collaborators |
| --- | --- |
| - Present administrative navigation and moderation categories.<br>- Display campsite and user profile lists and details.<br>- Present moderation actions.<br>- Require confirmation before destructive removal operations.<br>- Present successful removal and error feedback. | - AdminHomeViewModel<br>- AdminCampsitesViewModel<br>- AdminCampsiteViewModel<br>- AdminProfilesViewModel<br>- AdminProfileViewModel<br>- AdminRemoval<br>- AdminRoutes |

---

## Policy Review Feature (UI & Data)

### ReportStatus (Enum)

| Responsibilities | Collaborators |
| --- | --- |
| - Define the lifecycle of owner policy reports.<br>- Distinguish open, dismissed and resolved reports.<br>- Provide consistent report status information for administrative screens. | - Report<br>- ReportRepository<br>- PolicyReviewViewModel |

### ReportRepository / FirestoreReportRepository / FakeReportRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve and observe owner policy reports.<br>- Retrieve individual report details.<br>- Persist report lifecycle changes.<br>- Support dismissing or resolving reports.<br>- Provide Firestore and in-memory implementations. | - Report<br>- ReportStatus<br>- Firebase Firestore<br>- ReportsViewModel<br>- PolicyReviewViewModel |

### ReportsViewModel / ReportsUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe available policy reports.<br>- Present report summaries and status information.<br>- Provide report selection and filtering.<br>- Expose loading, empty and error states. | - ReportRepository<br>- Report<br>- ReportStatus<br>- ReportsScreen |

### PolicyReviewViewModel / PolicyReviewUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve the selected report and associated owner and campsite information.<br>- Present evidence and the application policy allegedly violated.<br>- Allow administrators to dismiss reports.<br>- Coordinate removal of owners who violate policy (US 03.07.01).<br>- Persist report resolution and expose operation feedback. | - ReportRepository<br>- UserRepository<br>- CampsiteRepository<br>- Report<br>- ReportStatus<br>- AdminRemoval<br>- PolicyReviewScreen |

### ReportsScreen / PolicyReviewScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display available policy reports.<br>- Present report details and evidence.<br>- Display owner and campsite information.<br>- Present dismissal and owner removal controls.<br>- Confirm destructive moderation actions.<br>- Display successful operation and error feedback. | - ReportsViewModel<br>- PolicyReviewViewModel<br>- AdminRemoveDialog<br>- Report<br>- AdminRoutes |

---

## Image Moderation Feature (UI & Data)

### AdminImagesViewModel / AdminImagesUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve uploaded campsite and profile image information.<br>- Associate images with their respective owners and profiles.<br>- Provide image browsing and filtering.<br>- Expose loading, loaded and empty states. | - CampsiteRepository<br>- UserRepository<br>- ImageRepository<br>- Image<br>- AdminImagesScreen |

### AdminImageViewModel / AdminImageUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve the selected image and associated uploader information.<br>- Display image metadata.<br>- Coordinate image removal through `AdminRemoval`.<br>- Clear associated image references.<br>- Support notifying the uploader of image removal.<br>- Expose operation success and failure states. | - ImageRepository<br>- CampsiteRepository<br>- UserRepository<br>- NotificationRepository<br>- AdminRemoval<br>- AdminImageScreen |

### AdminImagesScreen / AdminImageScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Present uploaded campsite and profile images.<br>- Allow administrators to inspect individual images.<br>- Display uploader information.<br>- Provide image removal controls.<br>- Require confirmation before removal.<br>- Display removal outcomes. | - AdminImagesViewModel<br>- AdminImageViewModel<br>- AdminRemoveDialog<br>- Image<br>- AdminRoutes |

---

## Notification Logs Feature (UI)

### NotificationLogViewModel / NotificationLogUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe notifications across all users.<br>- Resolve notification recipient information.<br>- Provide notification type, content and timestamp information.<br>- Expose read-only administrative notification log state.<br>- Handle loading and retrieval errors. | - NotificationRepository<br>- UserRepository<br>- Notification<br>- NotificationType<br>- NotificationLogScreen |

### NotificationLogScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display application-wide notification history.<br>- Present recipients, notification types, subjects, content and timestamps.<br>- Allow administrators to inspect notification records.<br>- Provide read-only log information. | - NotificationLogViewModel<br>- NotificationLogUiState<br>- Notification<br>- AdminRoutes<br>- TrailsTopBar |

---

## Ratings Feature (UI & Data)

### RatingRepository / FirestoreRatingRepository / FakeRatingRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Retrieve and observe ratings associated with campsites.<br>- Retrieve individual user ratings.<br>- Persist new and edited numerical ratings and written reviews.<br>- Support removal of ratings and written reviews.<br>- Provide Firestore and in-memory implementations. | - Rating<br>- Campsite<br>- User<br>- RatingLogic<br>- RatingSubmitter<br>- AdminRemoval |

### RatingLogic / RatingStats

| Responsibilities | Collaborators |
| --- | --- |
| - Validate numerical rating values.<br>- Determine rating eligibility.<br>- Prevent campsite owners from rating their own campsites.<br>- Calculate average rating and total rating count.<br>- Provide updated aggregate statistics after rating changes. | - Rating<br>- Campsite<br>- User<br>- RatingRepository<br>- RatingSubmitter |

### RatingSubmitter

| Responsibilities | Collaborators |
| --- | --- |
| - Coordinate submission and editing of campsite ratings.<br>- Validate rating eligibility and numerical score.<br>- Persist the user's rating and optional written review.<br>- Recalculate campsite rating aggregates.<br>- Persist updated average rating and rating count. | - RatingRepository<br>- CampsiteRepository<br>- RatingLogic<br>- Rating<br>- Campsite<br>- CurrentUser |

### RatingSectionViewModel / RatingSectionUiState

| Responsibilities | Collaborators |
| --- | --- |
| - Observe campsite ratings and written reviews.<br>- Resolve the current user's rating.<br>- Maintain rating form values and selected stars.<br>- Submit new or modified ratings through `RatingSubmitter`.<br>- Provide eligibility, loading and error states. | - RatingRepository<br>- RatingSubmitter<br>- RatingLogic<br>- CurrentUser<br>- RatingSection |

### RatingSection (Component)

| Responsibilities | Collaborators |
| --- | --- |
| - Display campsite average rating and rating count.<br>- Present user ratings and written reviews.<br>- Provide star selection and optional written review input.<br>- Support editing the current user's rating.<br>- Respect administrator removal of written reviews.<br>- Display submission and validation feedback. | - RatingSectionViewModel<br>- RatingSectionUiState<br>- Rating<br>- Campsite |

---

## App Policy Feature (UI)

### PolicyCard / PolicyContent

| Responsibilities | Collaborators |
| --- | --- |
| - Represent application policy and guideline content.<br>- Present expectations for campers and campsite owners.<br>- Provide policy information relevant to administrative report review. | - PolicyScreen<br>- GuidelinesScreen<br>- Report<br>- AdminRole |

### PolicyScreen / GuidelinesScreen

| Responsibilities | Collaborators |
| --- | --- |
| - Display application policies and community guidelines.<br>- Present acceptable behaviour and campsite owner obligations.<br>- Provide navigation from settings and profile management. | - PolicyCard<br>- PolicyContent<br>- Profile screens<br>- TrailsTopBar |

---

## App Shell & Navigation

### TrailsApp

| Responsibilities | Collaborators |
| --- | --- |
| - Serve as the main application composable.<br>- Initialize application navigation and identity management.<br>- Present the appropriate application shell for the current role.<br>- Coordinate navigation between camper, owner and administrative features.<br>- Preserve the current profile while switching roles. | - IdentityGate<br>- CurrentUser<br>- User<br>- Role<br>- AppContainer<br>- BottomBar<br>- Navigation routes |

### BottomNavTab / BottomBar

| Responsibilities | Collaborators |
| --- | --- |
| - Define available bottom navigation destinations.<br>- Display role-appropriate navigation tabs.<br>- Reflect the currently selected destination.<br>- Navigate between discovery, hosting, reservations, notifications and profile features as applicable. | - TrailsApp<br>- Role<br>- ShellRoutes<br>- CurrentUser |

### TrailsTopBar

| Responsibilities | Collaborators |
| --- | --- |
| - Provide consistent screen headings and navigation controls.<br>- Display back navigation and optional screen actions.<br>- Reuse common top bar styling throughout the application. | - TrailsApp<br>- Feature screens<br>- Navigation routes |

### Navigation Routes (AdminRoutes, ShellRoutes and feature navigation graphs)

| Responsibilities | Collaborators |
| --- | --- |
| - Define navigation routes and destination arguments.<br>- Register feature-specific composable destinations.<br>- Provide argument-safe route builders.<br>- Connect lottery sharing, reservations, messaging, discovery, profile and moderation features.<br>- Coordinate navigation according to the user's active role. | - TrailsApp<br>- WaitlistRoutes<br>- LotteryRoutes<br>- OwnerNotifyRoutes<br>- MessagingRoutes<br>- CampMatchNavigation<br>- AdminRoutes<br>- ShellRoutes |

### Shell screens (Settings, Notifications, Messages)

| Responsibilities | Collaborators |
| --- | --- |
| - Provide access to application settings and profile controls.<br>- Present notifications belonging to the current user.<br>- Provide access to reservation-related messaging.<br>- Connect feature screens with the application shell.<br>- Present appropriate empty states when no records exist. | - ProfileViewModel<br>- NotificationsTabViewModel<br>- NotificationList<br>- MessageRepository<br>- CurrentUser<br>- ShellRoutes<br>- TrailsTopBar |

---

## Wow Factor Features (CampMatch & Rolling Lottery)

### CamperPreferences

| Responsibilities | Collaborators |
| --- | --- |
| - Store the camper's personalized campsite preferences.<br>- Maintain selected preferred campsite characteristics and standardized tags.<br>- Provide preferences used for campsite compatibility scoring.<br>- Determine whether the camper has configured matching preferences. | - CamperTagRegistry<br>- PreferencesRepository<br>- CampsiteMatcher<br>- CampMatchViewModel |

### CamperTagOption / CamperTagRegistry / TagCategory

| Responsibilities | Collaborators |
| --- | --- |
| - Define standardized campsite preference tags.<br>- Organize tags into logical categories.<br>- Provide consistent tag identifiers for campers and campsite owners.<br>- Supply selectable preference and campsite amenity options. | - CamperPreferences<br>- Campsite<br>- CampsiteMatcher<br>- OwnerAmenitySuggestions<br>- CampMatchScreen |

### LotteryContext / MatchResult / MatchScoreBreakdown

| Responsibilities | Collaborators |
| --- | --- |
| - Represent lottery-related information used during campsite matching.<br>- Store computed campsite compatibility results.<br>- Provide score breakdowns and explanations.<br>- Support presenting personalized campsite comparisons. | - Lottery<br>- Campsite<br>- CamperPreferences<br>- CampsiteMatcher<br>- CampMatchItem |

### CampsiteMatcher

| Responsibilities | Collaborators |
| --- | --- |
| - Calculate personalized campsite compatibility through `calculateMatch`.<br>- Compare camper preferences with campsite characteristics and tags.<br>- Incorporate relevant lottery context into matching calculations.<br>- Return compatibility scores and explanatory breakdowns.<br>- Provide consistent scoring across discovery and booking screens. | - Campsite<br>- CamperPreferences<br>- CamperTagRegistry<br>- LotteryContext<br>- MatchResult<br>- MatchScoreBreakdown |

### PreferencesRepository / LocalPreferencesRepository / InMemoryPreferencesRepository

| Responsibilities | Collaborators |
| --- | --- |
| - Define operations for observing and saving camper preferences.<br>- Persist preferences locally on the device.<br>- Provide reactive preference updates.<br>- Supply an in-memory implementation for tests and previews.<br>- Allow matching features to access preferences independently of storage implementation. | - CamperPreferences<br>- AppContainer<br>- CampMatchViewModel<br>- BrowseViewModel<br>- SelectCampsiteViewModel |

### CampMatchViewModel / CampMatchUiState / CampMatchItem

| Responsibilities | Collaborators |
| --- | --- |
| - Load camper preferences and available campsite information.<br>- Maintain editable preference selections.<br>- Calculate campsite matching scores.<br>- Provide personalized campsite recommendations.<br>- Expose match explanations, campsite items and reactive UI states.<br>- Persist preference changes. | - PreferencesRepository<br>- CampsiteRepository<br>- LotteryRepository<br>- CampsiteMatcher<br>- CamperPreferences<br>- MatchResult<br>- CampMatchScreen |

### CampMatchScreen / CampMatchNavigation

| Responsibilities | Collaborators |
| --- | --- |
| - Present camper preference configuration.<br>- Display available preference categories and tags.<br>- Present personalized campsite recommendations.<br>- Display compatibility scores and explanations.<br>- Provide navigation to campsite details and preference editing. | - CampMatchViewModel<br>- CampMatchUiState<br>- CamperTagRegistry<br>- CampMatchItem<br>- MatchScoreBadge<br>- CampsiteDetailsScreen |

### CampMatchBanner / MatchScoreBadge / OwnerAmenitySuggestions

| Responsibilities | Collaborators |
| --- | --- |
| - Promote CampMatch preference configuration.<br>- Display personalized campsite match percentages.<br>- Provide reusable visual compatibility indicators.<br>- Suggest standardized amenity tags during owner campsite registration and editing.<br>- Maintain consistent matching presentation across campsite screens. | - CamperPreferences<br>- CamperTagRegistry<br>- CampsiteMatcher<br>- MatchResult<br>- BrowseScreen<br>- CampsiteFormScreen<br>- SelectCampsiteScreen |

### Home CampMatch Integration

| Responsibilities | Collaborators |
| --- | --- |
| - Integrate personalized campsite recommendations into the discovery screen.<br>- Observe configured camper preferences.<br>- Calculate and display campsite compatibility scores.<br>- Provide personalized campsite ordering.<br>- Display matching information on campsite summary and details screens.<br>- Provide access to CampMatch configuration. | - BrowseViewModel<br>- BrowseUiState<br>- BrowseScreen<br>- CampsiteSummaryCard<br>- CampsiteDetailsScreen<br>- PreferencesRepository<br>- CampsiteMatcher<br>- MatchScoreBadge<br>- CampMatchBanner |

### RollingLotteryEnrollmentToggle / RollingLotteryBadge / RollingLotteryConstants

| Responsibilities | Collaborators |
| --- | --- |
| - Allow owners to configure campsite participation in Rolling Lottery.<br>- Represent rolling lottery enrollment using a standardized campsite tag.<br>- Display rolling lottery indicators on relevant screens.<br>- Provide consistent rolling lottery configuration constants.<br>- Present rolling lottery cutoff information and participation explanations. | - Campsite<br>- Lottery<br>- CampsiteFormViewModel<br>- LotteryFormViewModel<br>- WaitlistScreen<br>- NotificationList |

### Lottery Rolling Configuration (LotteryDraft / LotteryFormUiState / LotteryFormViewModel / LotteryWizard / LotteryEditContent)

| Responsibilities | Collaborators |
| --- | --- |
| - Maintain rolling lottery configuration during lottery creation and editing.<br>- Configure the number of days before booking when rolling draws must stop.<br>- Provide a default cutoff of two days before booking.<br>- Validate rolling cutoff settings.<br>- Persist the rolling configuration with the lottery.<br>- Present rolling lottery settings during creation and editing. | - Lottery<br>- Campsite<br>- LotteryRepository<br>- RollingLotteryConstants<br>- LotteryWizard<br>- LotteryEditContent |

### Rolling Lottery Processing (Feature)

| Responsibilities | Collaborators |
| --- | --- |
| - Provide replacement invitations when lottery winners decline or fail to respond before their deadlines.<br>- Maintain eligible standby entrants.<br>- Calculate invitation expiry using the configured rolling cutoff.<br>- Prevent additional replacement invitations after the rolling cutoff.<br>- Reconcile overdue invitations through `reconcileExpiredInvites` and `expireOverdueInvites`.<br>- Process decline refills through `autoRollOnDecline`.<br>- Select replacement entrants through `drawNextReplacement`.<br>- Prevent duplicate replacement notifications.<br>- Respect entrant notification preferences.<br>- Allow standby entrants to withdraw from further consideration. | - Lottery<br>- Campsite<br>- WaitlistEntry<br>- WaitlistRepository<br>- FirestoreWaitlistRepository<br>- FakeWaitlistRepository<br>- NotificationRepository<br>- LotteryResultNotifier<br>- ReserveDatesViewModel<br>- NotificationList |

---

## Design Summary

Quadle Trails uses an MVVM architecture that separates domain models, persistence, UI state and presentation.

- Domain models represent users, campsites, lotteries, invitations, waitlist entries, reservations, ratings, messages and notifications.
- Repository interfaces abstract persistence from Firebase and provide interchangeable fake implementations for testing.
- ViewModels coordinate business operations and expose reactive UI states.
- Composable screens and reusable UI components present information and handle user interactions.
- Firebase Cloud Functions provide automatic lottery draws independently of the Android application.
- Shared lottery collaboration allows multiple campsite owners to participate in a single lottery.
- Rolling Lottery provides replacement booking opportunities before configured cutoffs.
- CampMatch provides personalized campsite recommendations using camper preferences.
- Administrative features support campsite, profile, image, rating, review and policy moderation, together with read-only notification and message logs.

These CRC cards document the final project architecture and the functionality introduced throughout the project, including Part 4 and both wow factors.
