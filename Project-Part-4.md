# Project Part 4

Final release (`35` remaining + new Part 4 stories, `102` story points — bringing the full backlog of **66 stories / 176 points** to **Done**), plus **Wow Factor** bonus features, Dokka documentation, Firestore persistence, security rules, and testing.

## What Was Done
- **Lottery & Automatic Draw:** Automated winner draws after registration closes, multi-owner shared lotteries, and winner listings on lottery details.
- **Multi-Campsite Winning & Booking:** Winner campsite selection, open booking calendar, booking-step rules confirmation, win declines, and Firestore reservation persistence.
- **Identity, Notifications & Security Rules:** Win/loss notifications, opt-out toggle, owner waitlist broadcasts & sent logs, live Firestore user profiles, and `doc/firestore.rules`.
- **My Reservations:** Active/past reservation views, booking/cancellation confirmations, policy-aware cancellation, and downloadable CSV exports.
- **Owner Reservations & Image Upload:** Booked-dates calendar, owner reservation filters & rejection notifications, and shared Firebase Storage photo uploads for campsites & profiles.
- **QR Codes & Messaging:** Unique campsite QR code generation/scanning, reservation chat between owners and campers, and admin message logs.
- **Admin Moderation, Ratings & Reviews:** Image moderation, owner policy review/removal, full notification log visibility, public campsite reviews, and rating/review moderation.
- **Wow Factor Bonus Features:** **CampMatch** weighted compatibility engine & Home/multi-site score badges/sorting, and **Rolling Lottery** cutoff configuration, 24h invite deadlines, automatic decline/expiry refills, standby **Withdraw**, and multi-camper debug testing.

## Work Distribution

### Part 4 — Core Stories
| Name | GitHub | Category | User stories | Files / folders |
|---|---|---|---|---|
| Neaz | NeazMZ06 | Search & Discovery, QR codes & Messaging | 02.02.01, 01.12.01, 02.12.01, 01.14.01, 03.12.01 | `ui/discovery/`, `ui/qr/`, `ui/messaging/`, `data/model/Message.kt`, Firestore `MessageRepository` |
| Ibrahim | ibr2309 | Campsite Management, Images, Bug Fixes & Testing | 01.08.02, 02.06.01, 02.07.01–02.07.03, 02.08.01 | `ui/campsite/` (incl. `BookedDatesScreen`, `OwnerReservationsScreen`, `ReservationDetailsScreen`), `FirebaseImageRepository`, `ui/common/ImagePicker.kt` |
| Skanda | skandarajeev | Lottery & Automatic Draw | 02.04.08, 02.05.01, 02.04.06 (draw winners view) | `ui/lottery/` (incl. `LotterySharingScreen`), `FirestoreLotteryRepository`, `FirestoreLotteryCollaborationRepository` |
| Chitkarsh | chitkarshrathi | Waitlist, Booking, Wow Factor, Bug Fixes & Testing | 01.04.01–01.04.03, 02.04.02, 02.11.01 (booking step), CampMatch & Rolling Lottery | `ui/waitlist/` (incl. `SelectCampsiteScreen`, `ReserveDatesScreen`, `RollingLotteryEnrollmentToggle`), `matcher/`, `FirestoreReservationRepository`, `FirestoreWaitlistRepository`, `data/testing/FirebaseTestSeeder.kt` |
| Aarav | aarav-kapoor-cs | Identity, Profile & Notifications | 01.03.01, 01.03.02, 01.10.01, 02.10.01, 02.10.02, 01.07.03, 01.08.01, 01.09.01 | `ui/notification/` (`NotificationsTabViewModel`, `LotteryResultNotifications`), `ui/ownernotify/`, `FirestoreNotificationRepository`, `FirestoreSentNotificationRepository`, `FirestoreUserRepository` |
| Zainab | zsaghir | Admin, Ratings & Reviews | 01.13.02, 03.03.01, 03.06.01, 03.07.01, 03.08.01, 03.09.01, 03.10.01 | `ui/admin/` (incl. `AdminImagesScreen`, `PolicyReviewScreen`, `NotificationLogScreen`, `AdminCampsiteScreen`, `RatingSubmitter`), `FirestoreRatingRepository`, `FirestoreReportRepository` |
| Kasey | kcstarlight7 | My Reservations | 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02 | `ui/reservation/` (`ReservationList`, `ReservationViewModel`), initial `ui/notification/` (`NotificationList`, `NotificationViewModel`, `Notification`) |

### Wow Factor — Team Contributions
| Name | GitHub | Category | Features | Files / folders |
|---|---|---|---|---|
| Chitkarsh | chitkarshrathi | CampMatch & Rolling Lottery | Designed and implemented the full CampMatch recommendation engine (weighted matching, persistent camper preferences, Home & multi-site score badges and sorting) and Rolling Lottery system (24h invite windows, cutoff configuration, automatic decline/expiry refills, standby withdraw flow, and multi-camper test seeding/role switching) | `matcher/`, `ui/waitlist/` (`RollingLotteryEnrollmentToggle`, `ReserveDatesViewModel`, `SelectCampsiteViewModel`, `WaitlistViewModel`), `ui/discovery/` (`BrowseUiState`, `BrowseScreen`, `CampsiteSummaryCard`, `CampsiteDetailsScreen`), `ui/lottery/`, `ui/notification/`, `ui/testing/`, `data/model/` (`Lottery`, `WaitlistEntry`, `Notification`), `FirestoreWaitlistRepository`, `FakeWaitlistRepository`, `data/testing/FirebaseTestSeeder.kt`, `AppContainer` |
| Ibrahim | ibr2309 | Bug Fixes & Integration Support | Assisted with bug fixes, code fixes, and resolving merge conflicts across CampMatch and Rolling Lottery | `ui/waitlist/`, `ui/discovery/`, `ui/campsite/` |

## Bug Fixes & Testing — Team Contributions

| Name | GitHub | Category | Contributions | Files / folders |
|---|---|---|---|---|
| Chitkarsh | chitkarshrathi | App-Wide Bug Fixes & Testing | Fixed bugs across waitlist, booking, notifications, discovery, navigation, and reservations; built end-to-end Firestore seeding (`FirebaseTestSeeder`) and debug role-switching support (`TestingRoleViewModel`, `TestingRoleGate`); wrote and ran unit and UI instrumentation tests | `ui/waitlist/`, `ui/notification/`, `ui/discovery/`, `ui/navigation/`, `ui/reservation/`, `ui/shell/`, `ui/testing/`, `data/testing/FirebaseTestSeeder.kt`, `data/model/Notification.kt`, `data/fake/`, `FirestoreWaitlistRepository`, `app/src/test/`, `app/src/androidTest/` |
| Ibrahim | ibr2309 | App-Wide Bug Fixes, Integration & Testing | Fixed duplicate reservation confirmation/cancellation notifications (`ReservationViewModel` keyed send) and waitlist registration-window gating (`RegistrationWindow`); fixed bugs across campsite management, discovery, and shared profile photo upload (`01.08.02`); helped resolve branch merge conflicts and ran unit and UI tests | `ui/reservation/` (`ReservationViewModel.kt`), `ui/waitlist/` (`RegistrationWindow.kt`), `ui/campsite/`, `ui/profile/` (`ProfilePhotoState.kt`, `EditProfileScreen.kt`), `ui/discovery/`, `app/src/test/`, `app/src/androidTest/` |
| Aarav | aarav-kapoor-cs | Identity, Profile, Notifications, Security Rules & Bug Fixes | Bug fixes and Firestore security rule/integration updates across identity, profile management, mode switching, camper notifications, and owner notifications (`01.03.01`, `01.03.02`, `01.07.03`, `01.08.01`, `01.09.01`, `01.10.01`, `02.10.01`, `02.10.02`, `03.11.01`) | `ui/profile/` (incl. `SignUpScreen`, `IdentityGate`, `NotificationSetting`), `ui/notification/` (`NotificationsTabViewModel`, `LotteryResultNotifications`), `ui/ownernotify/`, `data/device/DeviceIdProvider.kt`, `FirestoreUserRepository`, `FirestoreNotificationRepository`, `FirestoreSentNotificationRepository`, `doc/firestore.rules` |
| Zainab | zsaghir | Admin Notifications, Review Bug Fixes & User Story Testing | Fixed admin notification logs so all notifications are visible; fixed bugs for reviewing and moderation; performing extensive execution testing across each user story and adding new unit tests where needed | `ui/admin/` (incl. `NotificationLogScreen`, `NotificationLogViewModel`, `PolicyReviewScreen`, `PolicyReviewViewModel`, `AdminCampsiteScreen`, `RatingSection`, `RatingSubmitter`), `app/src/test/java/com/example/trails/ui/admin/` |
| Neaz | NeazMZ06 | Discovery, QR & Messaging Bug Fixes, Integration & Testing | Fixed **Join Lottery** showing on campsites with no lottery ("Lottery ID cannot be blank") in the shared waitlist code; fixed the discovery Compose Preview error and broken unit tests; wired QR codes and messaging into teammates' screens; ran unit, UI and live Firestore tests after each merge from main (`02.02.01`, `01.12.01`, `02.12.01`, `01.14.01`, `03.12.01`) | `ui/discovery/` (incl. `CampsiteDetailsScreen`), `ui/waitlist/` (`JoinLotterySection`, `WaitlistScreen`), `ui/qr/`, `ui/messaging/`, `ui/shell/MessagesScreen.kt`, `ui/navigation/BottomNavTabs.kt`, `ui/admin/AdminHomeScreen.kt`, `app/src/test/`, `app/src/androidTest/` |

## Links
- **[Dokka API Documentation](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/doc/dokka)** (`./gradlew dokkaHtml` → `doc/dokka`)
- **[UML Diagram](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/doc)** in `doc/`
- **[CRC Cards](https://github.com/cmput301f26-quadle/quadle-trails/wiki/CRC-Cards)**
- **[Unit Tests](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/Trails/app/src/test/java/com/example/trails)** | **[UI (Intent) Tests](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/Trails/app/src/androidTest/java/com/example/trails)** | **[`FirebaseTestSeeder`](https://github.com/cmput301f26-quadle/quadle-trails/blob/main/Trails/app/src/main/java/com/example/trails/data/testing/FirebaseTestSeeder.kt)**