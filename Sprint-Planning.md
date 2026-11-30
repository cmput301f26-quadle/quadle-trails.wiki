
# Sprint Planning

Weekly sprint plans for Project Parts 3 and 4. Each sprint lists the tasks, who owns them, the time estimated and spent, and when they were finished. Meeting decisions are in [Meeting Logs](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Meeting-Logs).

> Time-record note: Existing recorded hours have been preserved. Newly added estimates use 2–4 hour allocations. Time spent marked with an asterisk (*) represents an approximate estimate requiring confirmation by the task owner. Team story-selection hours represent meeting duration. Onboarding and code-review hours are per member.

---

## Sprint 1: Planning and project skeleton

**Dates:** Oct 26 – Nov 1, 2026

**Sprint goal:** Turn the Part 2 design (backlog, CRC cards, storyboards) into a runnable app skeleton, so every member can build their Part 3 stories in their own package without merge conflicts.

| Task | Owner | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|
| Choose the 30 halfway stories and split them by category (Discovery, Campsite management, Lottery, Waitlist, Identity/Profile, App shell & Admin) | Whole team | 2 h | 3 h | Done | Oct 22 (Meeting 3) |
| Build the project skeleton: Kotlin + Jetpack Compose app, theme, data models from the CRC cards, repository interfaces with fake versions and sample data, `AppContainer`, navigation split per package, placeholder screens with an owner header on every file | Zainab | 4 h | 6 h | Done | Oct 26 |
| Align the skeleton with the wiki (class names match the CRC cards, screens match the storyboards) | Zainab | 1 h | 1 h | Done | Oct 26 |
| Review and merge the skeleton (PR #61) | Chitkarsh | 0.5 h | 0.5 h | Done | Oct 27 |
| Meet the TA: sprint plans, aim for 31 stories as a buffer, approve the wow factor options | Chitkarsh | 1 h | 1 h | Done | Oct 29 (Meeting 4) |
| Pull the skeleton, create a feature branch and read their own package before Sprint 2 | Each member | 1 h per member | 2 h per member | Done | Nov 1 |

### Sprint 1 review

- **Finished:** the skeleton is on `main`. Every package has an owner, so members can work in parallel.
- **Carried into Sprint 2:** all user story implementation (first story commits on Nov 3).
- **Decided for Sprint 2:** complete 31 stories (one extra as a buffer), with unit tests, intent tests and KDoc for every class.

---

## Sprint 2: Building the halfway stories

**Dates:** Nov 2 – Nov 8, 2026

**Sprint goal:** Build the halfway user stories on top of the skeleton, each with unit tests, intent tests and KDoc, and merge them into `main` through reviewed pull requests.

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Campsite validation, and tests for the campsite model and fake repository | Ibrahim | 02.01.01 | 2 h | 2 h | Done | Nov 3 |
| App-wide dark green theme from the Figma mockups (PR #63) | Ibrahim | — | 1 h | 1.5 h | Done | Nov 3 |
| My Campsites list | Ibrahim | 02.03.01 | 2 h | 3 h | Done | Nov 4 |
| Register and edit campsite form with tags (PR #65) | Ibrahim | 02.01.01, 02.01.03 | 3 h | 4 h | Done | Nov 4 |
| View my campsite (PR #66) | Ibrahim | 02.01.04 | 2 h | 2.5 h | Done | Nov 4 |
| Campsite map pin and promo photo picker; photo upload to Firebase Storage deferred to the final part (PRs #67, #68) | Ibrahim | 02.01.02 | 3 h | 4 h | Done | Nov 5 |
| Availability calendar on the form and details page (PR #70) | Ibrahim | 02.01.02, 02.01.04 | 2 h | 3 h | Done | Nov 5 |
| Store campsites in Firestore: document mapping, lazy Firebase start-up, no crash when a read is denied (PR #87) | Ibrahim | 02.01.01 – 02.01.04 | 2 h | 3 h | Done | Nov 6 |
| Switch the app's campsites, lotteries and waitlists to Firestore (PR #93) | Ibrahim | — | 3 h | 4 h | Done | Nov 6 |
| Bottom navigation bar with Figma icons, mode-based Home and Settings (PR #69) | Zainab | App shell | 3 h | 5 h | Done | Nov 5 |
| Admin: browse campsites (PR #74) | Zainab | 03.04.01 | 2 h | 2.5 h | Done | Nov 5 |
| Admin: browse profiles and view one profile (PR #75) | Zainab | 03.05.01 | 2 h | 2 h | Done | Nov 5 |
| Rate a campsite from the details page (PR #77) | Zainab | 01.13.01 | 3 h | 3 h | Done | Nov 6 |
| Admin: remove a campsite, with its lotteries and waitlist entries (PR #84) | Zainab | 03.01.01 | 2 h | 2 h | Done | Nov 6 |
| Admin: remove a profile, with the user's waitlist entries and campsites (PR #86) | Zainab | 03.02.01 | 2 h | 1.5 h | Done | Nov 6 |
| App policy and camping guidelines screens (PRs #88, #92) | Zainab | 01.11.01 | 1 h | 1.5 h | Done | Nov 6 |
| App shell polish: admin home with live counts, empty Notifications / Messages tabs, shared top bar on admin screens (PR #92) | Zainab | App shell | 1.5 h | 1 h | Done | Nov 6 |
| Sprint Planning wiki page and backlog updates | Zainab | — | 1 h | 1 h | Done | Nov 6 |
| Waitlist: join and leave from campsite details, rules agreement, owner's waitlist entrants list (PR #71) | Chitkarsh | 01.01.06, 01.02.01, 01.02.02, 02.09.01, 02.11.01 | 15 h | 19 h | Done | Nov 5 |
| Shared top bar for all screens (PR #81) | Chitkarsh | App shell | 0.5 h | 0.75 h | Done | Nov 6 |
| Waitlist screen loads entries from Firestore (PR #90) | Chitkarsh | 01.02.01, 02.09.01 | 2 h | 2 h | Done | Nov 6 |
| KDoc, descriptions and file headers for the waitlist code | Chitkarsh | — | 0.5 h | 0.5 h | Done | Nov 6 |
| Campsite summary card and campsite details screen (PRs #72, #73) | Neaz | 01.01.04, 01.01.05 | 2 h | 3 h | Done | Nov 5 |
| Search, filter and filtered list of campsites, with UI tests (PRs #79, #80) | Neaz | 01.01.01, 01.01.02, 01.01.03 | 2 h | 3 h | Done | Nov 6 |
| Filter page updates, bug fixes and documentation (PRs #82, #83, #85) | Neaz | 01.01.02, 01.01.03 | 2 h | 2 h | Done | Nov 6 |
| Lottery form rules, date helpers, date range sheet and sample lottery data | Skanda | 02.04.01, 02.04.03, 02.04.04 | 3 h | 4 h | Done | Nov 5 |
| New lottery wizard, edit lottery, lottery details, delete an empty lottery, Lotteries tab on Hosting (PR #78) | Skanda | 02.04.01 – 02.04.07 | 4 h | 6 h | Done | Nov 6 |
| UI tests for the lottery screens (PR #89) | Skanda | 02.04.01 – 02.04.07 | 2 h | 3 h | Done | Nov 6 |
| Device identity: sample users, Welcome, Welcome back and Device profile screens, Firebase anonymous sign-in provider (built, switched on in Part 4) (PR #91) | Aarav | 01.09.01 | 3 h | 5 h | Done | Nov 6 |
| Edit profile: name, email and phone with validation, saved through UserRepository (PR #91) | Aarav | 01.07.03 | 2 h | 3 h | Done | Nov 6 |
| Delete profile with confirmation dialog, also removes the user's waitlist entries (PR #91) | Aarav | 01.08.01 | 2 h | 2 h | Done | Nov 6 |
| Mode pill and "Use Quadle as" sheet: switch between admin / owner / camper (PR #91) | Aarav | 03.11.01 | 2 h | 3 h | Done | Nov 6 |
| Sample user switcher so the team and TA can test every role without changing code (PR #95) | Aarav | 01.09.01, 03.11.01 | 1 h | 1.5 h | Done | Nov 6 |
| Unit and intent tests, KDoc and file headers for the profile code | Aarav | 01.09.01, 01.07.03, 01.08.01, 03.11.01 | 3 h | 4 h | Done | Nov 6 |
| CRC cards for Identity, Profile & Roles | Aarav | — | 0.5 h | 1 h | Done | Nov 6 |
| Code review: every pull request was reviewed and merged by another member | Whole team | — | 2 h per member | 3 h per member | Done | Ongoing |

### Sprint 2 review

- **Merged:** 32 user stories, above the 31-story target from Meeting 4, plus the app shell (bottom navigation, theme, shared top bar, admin home).
- **Storage:** campsites, lotteries and waitlists now use Firestore; users and ratings still use the fake repositories (Firestore versions planned for Part 4).
- **Identity:** the app runs as sample users (Priya Sharma as Camper, Daniel Whitehorse as Owner, Morgan Lee as Admin), switched in the app from Settings → Profile → Device profile. Firebase anonymous sign-in is built and will be switched on in Part 4, together with storing users in Firestore.
- **Still in review at the end of Sprint 2:** KDoc and header updates for the waitlist code.
- **Halfway stories not started yet (moved to Part 4):** 01.03.01, 01.03.02 (win and lose notifications), 01.04.01 (see dates after winning), 01.12.01 and 02.02.01 (QR codes), 02.05.01 (draw winners).

---

## Sprint 3: Building the Part 4 stories

**Dates:** Nov 20 – Nov 27, 2026

**Sprint goal:** Build the shared Part 4 data first (reservations, notifications, messages, reports, Firebase sign-in and Storage), then the remaining user stories on top of it, following the [Project Part 4](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Project-Part-4) plan. Merge the implemented stories into `main` with unit tests, intent tests and KDoc.

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Part 4 plan wiki page: remaining and new stories, Part 3 gaps, who does what, sprints and risks | Zainab | — | 2 h | 3 h | Done | Nov 20 |
| Mode pill on every home screen (Admin, Owner, Camper) and Settings highlighted on Device profile and Choose a mode (PR #102) | Zainab | 03.11.01 (support) | 2 h | 2.5 h | Done | Nov 24 |
| Policy review: Report model and repositories, Needs review card, policy reports list, Policy review screen, remove owner and dismiss reports (PR #105) | Zainab | 03.07.01 | 4 h | 5 h | Done | Nov 24 |
| Admin removes ratings and reviews that violate app policy; removing a campsite also removes its ratings (PR #105) | Zainab | 03.09.01, 03.10.01, 03.01.01 (gap) | 4 h | 4 h | Done | Nov 24 |
| `ReservationRepository`, `ReservationStatus`, fake repository and tests (PR #106) | Chitkarsh | Shared | 2 h | 2.5 h | Done | Nov 25 |
| Part 3 bug fixes (PR #107) | Chitkarsh | — | 1 h | 1 h | Done | Nov 25 |
| Winner booking: waitlist transitions, multi-campsite selection, booking calendar with open and booked days, decline, winner banner and claim flow, confirm reservation with rules agreement (PR #109) | Chitkarsh | 02.04.02, 01.04.01, 01.04.02, 01.04.03, 02.11.01 (gap) | 8 h | 10 h | Done | Nov 25 |
| Shared stay-date formatting used across the booking and reservation screens (PR #118) | Chitkarsh | — | 0.5 h | 0.5 h | Done | Nov 26 |
| Booked days shown red and locked on the availability calendar (PR #108) | Ibrahim | 02.06.01 | 2 h | 2 h | Done | Nov 25 |
| Booked dates screen and owner reservation lists: active, past and cancelled (PR #111) | Ibrahim | 02.06.01, 02.07.01, 02.07.02, 02.07.03 | 4 h | 5 h | Done | Nov 25 |
| Reservation details and reject a reservation (PR #119) | Ibrahim | 02.08.01 | 2 h | 3 h | Done | Nov 26 |
| Profile photo with a shared image picker and uploader on Firebase Storage (PR #123) | Ibrahim | 01.08.02, 02.01.02 (gap) | 3 h | 4 h | Done | Nov 26 |
| Generate a campsite QR code and scan it to open the campsite (PR #110) | Neaz | 02.02.01, 01.12.01 | 4 h | 5 h | Done | Nov 25 |
| Messaging: owner messages a guest, camper messages the owner, admin message log (PR #114) | Neaz | 02.12.01, 01.14.01, 03.12.01 | 6 h | 7 h | Done | Nov 25 |
| Scheduled Cloud Function that draws winners automatically when registration ends (PR #112) | Skanda | 02.05.01 | 5 h | 6 h | Done | Nov 25 |
| Debug role selection and admin mode switching for testing (PR #113) | Skanda | — | 1 h | 1.5 h | Done | Nov 25 |
| Joint lottery invitations with other owners and automatic draw UI (PR #116) | Skanda | 02.04.08, 02.05.01 | 4 h | 5 h | Done | Nov 26 |
| Lottery tests updated for joint lotteries and automatic draws (PR #121) | Skanda | 02.04.08, 02.05.01 | 1.5 h | 2 h | Done | Nov 26 |
| Notifications and reservations for campers: notification repository and display, reservation list with cancel, confirmations, CSV, opening reservations from a notification (PR #115) | Kasey | 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02 | 8 h | 10 h | Done | Nov 26 |
| Firebase sign-in, users stored in Firestore, Become a host (PR #120) | Aarav | 01.09.01, 03.11.01 (gap) | 3 h | 4 h | Done | Nov 26 |
| Owner notifies everyone on a lottery's waitlist and views sent notifications (PR #122) | Aarav | 02.10.01, 02.10.02 | 4 h | 5 h | Done | Nov 26 |
| Sample sessions signed in to Firebase so database rules can check the user (PR #124) | Aarav | 01.09.01 | 1 h | 1 h | Done | Nov 26 |
| Lottery result notifications, opt out of notifications, live Notifications tab (PR #126) | Aarav | 01.03.01, 01.03.02, 01.10.01 | 4 h | 5 h | Done | Nov 27 |
| Code review: every pull request was reviewed and merged by another member | Whole team | — | 2 h per member | 3 h per member | Done | Ongoing |

### Sprint 3 review

- **Merged:** 31 of the 35 Part 4 stories, plus the shared Part 4 data: reservations, notifications, messages, reports, Firebase sign-in, users in Firestore and Firebase Storage.
- **Part 3 gaps closed:** users saved in Firestore, rules agreement at the booking step, photo upload, booked days on the calendar, real QR codes, mode pill on every home screen, and removing a campsite also removes its ratings.
- **Carried into Sprint 4:** admin image moderation (03.06.01, 03.03.01), notification logs (03.08.01), showing other people's reviews (01.13.02), the wow factors, generated KDoc, and final full-app testing.

---

## Sprint 4: Final stories, wow factors and documentation

**Dates:** Nov 27 – Nov 30, 2026

**Sprint goal:** Finish the remaining Part 4 user stories, integrate CampMatch and Rolling Lottery, resolve bugs identified during full-app testing, improve the application UI, generate KDoc and UML documentation, and prepare the final submission.

### Final user stories and administrative features

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Admin browses uploaded images and removes them; the owner is notified (PR #127) | Zainab | 03.06.01, 03.03.01 | 3 h | 3.5 h | Done | Nov 28 |
| Admin notification logs with search, filter chips and a detail view; merged with the images work (PR #129) | Zainab | 03.08.01 | 3 h | 4.5 h | Done | Nov 29 |
| Display other campers' reviews, allow posting and editing reviews, store ratings in Firestore and synchronize campsite rating averages (PR #141) | Zainab | 01.13.02 | 2 h | 3 h* | Done | Nov 30 |
| Extend administrative policy moderation with flagging of campsites, profiles and images, persistent Firestore reports and notification viewing improvements (PR #144) | Zainab | 03.07.01, 03.08.01 | 3 h | 4 h* | Done | Nov 30 |
| Reservations and notifications: file headers, tests and fixes (PR #128) | Kasey | 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02 | 2 h | 2 h | Done | Nov 28 |
| Firestore security rules for notification access and user role protection (PR #133) | Aarav | 03.08.01 (support) | 1 h | 2 h* | Done | Nov 30 |
| Improve the sign-up requirement, signed-in screen and returning-device experience; fix the ComposeNotification test (PR #133) | Aarav | 01.09.01, 02.10.01 | 3 h | 3 h* | Done | Nov 30 |

### Wow factors and application integration

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Wow factor: Rolling Lottery that redraws when a winner declines or their booking time runs out, and CampMatch campsite recommendations with match scores (PR #130) | Chitkarsh | Wow factor | 8 h | 4 h* | Done | Nov 30 |
| CampMatch preference persistence, weighted compatibility scoring, standardized preference tags, recommendation explanations and preference configuration screens (PR #130, included in wow factor implementation) | Chitkarsh | CampMatch | 4 h | Included above | Done | Nov 30 |
| Integrate CampMatch score badges, personalized sorting and recommendations into campsite discovery and multi-campsite lottery winner selection (PR #130, included in wow factor implementation) | Chitkarsh | CampMatch | 3 h | Included above | Done | Nov 30 |
| Implement rolling lottery cutoff configuration, 24-hour invitation windows, automatic replacement draws, standby participation and withdrawal (PR #130, included in wow factor implementation) | Chitkarsh | Rolling Lottery | 4 h | Included above | Done | Nov 30 |
| Integrate rolling invitation expiration into notification cards, waitlist status transitions and reservation confirmation (PR #130, included in wow factor implementation) | Chitkarsh | Rolling Lottery | 3 h | Included above | Done | Nov 30 |
| Assist with CampMatch and Rolling Lottery integration, resolve merge conflicts and fix campsite, discovery and waitlist compatibility issues | Ibrahim | Wow factor support | 3 h | 3 h* | Done | Nov 30 |

### Final application redesign

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Redesign device registration with one-tap sign-up, generated profile names, optional email and direct entry for returning devices (PR #146) | Skanda | 01.09.01, 01.07.03 | 3 h | 3 h* | Done | Nov 30 |
| Redesign the camper home screen with Explore, My lotteries and Bookings tabs; display joined lotteries, participation status and unclaimed wins (PR #146) | Skanda | 01.01.01, 01.02.01, 01.05.01 | 4 h | 4 h* | Done | Nov 30 |
| Improve visual distinction between camper, owner and administrator modes using role-specific colours, mode indicators, labelled navigation and role-switching prompts (PR #146) | Skanda | 03.11.01 | 3 h | 4 h* | Done | Nov 30 |
| Prevent owners and collaborating owners from joining their own lotteries; require camper mode for booking actions (PR #146) | Skanda | 01.02.01, 02.04.08 | 2 h | 3 h* | Done | Nov 30 |
| Save entrant booking contact details for campsite owners and introduce reservation contact access rules (PR #146) | Skanda | 01.04.01, 01.04.02, 02.07.01 | 3 h | 3 h* | Done | Nov 30 |
| Introduce application branding: launcher icon, branded splash screen, logo, loading animations and reusable loading components (PR #146) | Skanda | App-wide UI | 4 h | 4 h* | Done | Nov 30 |
| Introduce generated mascot profile images, contextual mascot advice, improved empty and error states, optional tips and reduced-animation settings (PR #146) | Skanda | App-wide UI | 3 h | 4 h* | Done | Nov 30 |
| Display lottery registration status directly on campsite cards, separate campsites with closed registration, and provide fallback illustrations for missing campsite photos (PR #146) | Skanda | 01.01.04, 01.01.05 | 2 h | 3 h* | Done | Nov 30 |
| Rebase the redesigned application onto the latest `main`, verify the debug build, run 984 unit tests and compile UI tests (PR #146) | Skanda | Testing and integration | 3 h | 3 h* | Done | Nov 30 |

### Final bug fixes and integration testing

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Exclude past days from campsite availability calendars and booking date selection (PR #132) | Ibrahim | 02.06.01, 01.04.01 | 2 h | 2 h* | Done | Nov 30 |
| Fix administrative removal of campsites and owners participating in locked or shared lotteries using `LotteryRepository.removeCampsite` (PR #137) | Ibrahim | 03.01.01, 03.02.01, 03.07.01 | 3 h | 4 h* | Done | Nov 30 |
| Fix Firestore security rules to permit administrators to remove profile image references without granting unrestricted profile editing access; add rules tests (PR #137) | Ibrahim | 03.03.01 | 2 h | 3 h* | Done | Nov 30 |
| Correct reservation classification into Active and Past tabs, display appropriate reservation status badges and restrict cancellation to active reservations (PR #137) | Ibrahim | 01.05.01, 01.05.02, 01.06.01 | 3 h | 3 h* | Done | Nov 30 |
| Prevent duplicate reservation confirmation and cancellation notifications using stable notification keys (PR #137) | Ibrahim | 01.06.02, 01.07.01, 01.07.02 | 2 h | 3 h* | Done | Nov 30 |
| Fix lottery registration validation so entrants cannot join outside the registration window; restrict entrant roster access to authorized lottery owners (PR #137) | Ibrahim | 01.02.01, 02.09.01 | 3 h | 3 h* | Done | Nov 30 |
| Improve campsite date filtering with a monthly calendar and require availability across the entire selected date range (PR #137) | Ibrahim | 01.01.02, 01.01.03 | 2 h | 3 h* | Done | Nov 30 |
| Add direct access to View entrants, Notify entrants and Sent notifications from the owner's lottery details screen (PR #137) | Ibrahim | 02.09.01, 02.10.01, 02.10.02 | 3 h | 3 h* | Done | Nov 30 |
| Deploy the automatic lottery draw Cloud Function to Firebase and upgrade the `firebase-functions` dependency (PR #137) | Ibrahim | 02.05.01 (deployment support) | 2 h | 3 h* | Done | Nov 30 |
| Prevent owners without eligible campsites from issuing collaboration invitations and clarify campsite requirements in the lottery wizard (PR #143) | Ibrahim | 02.04.08 | 2 h | 2 h* | Done | Nov 30 |
| Fix single-campsite and multi-campsite lottery notification routing, duplicate cards and missing lottery/campsite references (PR #138) | Chitkarsh | 01.03.01, 01.04.01, 01.04.02 | 3 h | 4 h* | Done | Nov 30 |
| Expire lottery invitations after booking confirmation or decline, prevent repeat claims, and guard reservation screens against invalid invitations (PR #138) | Chitkarsh | 01.04.01, 01.04.02, 01.04.03 | 3 h | 3 h* | Done | Nov 30 |
| Fix navigation state, reservation image loading, pricing retrieval, duplicate reservation entries and reservation date timezone formatting (PR #138) | Chitkarsh | Booking and app shell | 4 h | 4 h* | Done | Nov 30 |
| Improve discovery search to match campsite names, locations and tags; remove irrelevant search results (PR #138) | Chitkarsh | 01.01.01, 01.01.03 | 2 h | 3 h* | Done | Nov 30 |
| Implement `FirebaseTestSeeder` and debug testing controls for real Firestore lottery wins, losses, multi-campsite bookings, test data cleanup and repeated end-to-end scenarios (PR #138) | Chitkarsh | Testing infrastructure | 4 h | 4 h* | Done | Nov 30 |
| Add and update unit and UI tests covering notifications, reservations, navigation, waitlist, campsite selection and discovery (PR #138) | Chitkarsh | Testing | 3 h | 4 h* | Done | Nov 30 |
| Perform full-app testing, identify integration bugs, and add regression tests for administrative removal, reservation classification, search and lottery registration (PR #137) | Ibrahim | Testing | 4 h | 4 h* | Done | Nov 30 |
| Final end-to-end testing of registration, lottery creation, joining, drawing, claiming, booking, cancellation and rejection | Whole team | — | 2 h | 3 h* per member | Testing performed; final all-flow sign-off to confirm | Nov 30 |

### Documentation and final submission preparation

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Sprint Planning page (Sprints 3 and 4) and backlog status updates | Zainab | — | 1 h | 1 h | Done | Nov 29 |
| Configure Dokka documentation generation and GitHub Actions automation for `doc/dokka` (PR #131) | Chitkarsh | Documentation | 2 h | 3 h* | Done | Nov 30 |
| Update Dokka workflow permissions and automatically create documentation pull requests after changes on `main` (PR #140) | Chitkarsh | Documentation | 2 h | 2 h* | Done | Nov 30 |
| Automatically generated updated Dokka documentation (PR #139) | GitHub Actions / Chitkarsh | Documentation | — | Automated | Generated; awaiting merge | Nov 30 |
| Redraw the Part 4 UML class diagrams from the implemented code, including notification and messaging architecture (PR #142) | Ibrahim | Documentation | 4 h | 4 h* | Done | Nov 30 |
| Final documentation improvements for assigned application features (PR #145) | Neaz | Documentation | 2 h | 2 h* | Done | Nov 30 |
| Update Product Backlog issue assignments, story completion statuses and Work Distribution documentation | Chitkarsh | Documentation | 3 h | 3 h* | Done | Nov 30 |
| Update CRC cards to reflect the Part 4 implementation, shared lotteries, automatic draws, notifications, messaging, moderation and both wow factors | Whole team | Documentation | 1 h per member | 2 h* per member | Final update to verify | — |
| Reconcile the wiki storyboards and CRC cards with the final application redesign introduced by PR #146 | Whole team | Documentation | 3 h per member | — | Final consistency check | — |
| Review, integrate and merge final feature branches and bug fixes into `main` | Whole team | — | 1 h per member | 2 h* per member | Done for feature integration | Nov 30 |

### Sprint 4 review

- **User story completion:** The remaining campsite review story (US 01.13.02) was completed and merged through PR #141, bringing the project to 35 of 35 Part 4 stories and 66 of 66 total stories according to the existing sprint accounting.
- **Wow factors completed:** CampMatch and Rolling Lottery were integrated into `main` through PR #130.
- **CampMatch:** Personalized camper preferences, weighted campsite compatibility scores, standardized tags, recommendation explanations, discovery integration and multi-campsite winner selection.
- **Rolling Lottery:** Configurable cutoffs, time-limited invitations, replacement draws following declines or expiration, standby participation and withdrawal.
- **Final administrative features:** Image moderation, notification logs, campsite reviews, persistent ratings, policy reports and administrative flagging.
- **Identity and security:** Firebase anonymous authentication, persistent user profiles, notification preferences, owner notification history and updated Firestore access rules.
- **Automatic lottery draws:** Scheduled Firebase Cloud Function implemented by Skanda and deployed with integration support from Ibrahim.
- **Application redesign:** Skanda's final redesign introduced one-tap registration, camper lottery and booking tabs, clearer role indicators, branded loading and splash screens, mascots, improved registration visibility, and updated booking contact information.
- **Bug fixes:** Ibrahim and Chitkarsh addressed issues across reservation management, availability calendars, search, lottery registration, notification duplication, navigation, administrative removal and booking invitation expiration.
- **Testing:** Unit tests, regression tests, Firestore test data seeding and UI test compilation were performed. The final UI redesign reported 984 passing unit tests and a successful debug build.
- **Documentation:** Updated UML diagrams, automated Dokka generation, updated project backlog, sprint planning and work distribution.
- **Integration:** Final human-authored feature pull requests through PR #146 were merged into `main`.
- **Remaining verification:** Confirm deployment and testing of the new reservation contact security rules, complete final wiki consistency checks, confirm full end-to-end sign-off and merge the latest automatically generated Dokka documentation.

---

## Final Part 4 Sprint Summary

| Team member | Main Part 4 responsibilities | Final sprint contributions | Implementation status |
|---|---|---|---|
| Zainab | Admin moderation, ratings, reviews, reports and notification logs | Image moderation, persistent ratings and reviews, administrative flagging, policy reports, sprint planning and code review | Done |
| Chitkarsh | Waitlist, lottery winner booking, reservation infrastructure and wow factors | CampMatch, Rolling Lottery, notification and search fixes, booking invitation expiration, Firebase test seeding, regression testing, Dokka automation and wiki updates | Done |
| Skanda | Lottery creation, automatic draws and shared lotteries | Final application redesign, one-tap registration, camper lottery tabs, role indicators, application branding, mascots, reservation contacts and final build verification | Done |
| Ibrahim | Campsite management, image uploads, booked dates and owner reservation management | Full-app testing, integration fixes, Firestore rule fixes, automatic draw deployment, availability validation, reservation fixes, lottery collaboration fixes and UML diagrams | Done |
| Aarav | Device identity, profile management and notifications | Firebase authentication, sign-up improvements, notification preferences, notification security rules, owner notification composition and sent notification history | Done |
| Neaz | Campsite discovery, filtering, QR codes and messaging | Promotional QR generation, QR scanning, entrant-owner messaging, administrator message logs and final documentation updates | Done |
| Kasey | Camper reservation management and notifications | Reservation lists, cancellation, booking confirmations, CSV export, notification display, tests, file headers and final fixes | Done |

---

## Final project outcome

- **Total user stories:** 66
- **Part 3 user stories:** 32
- **Part 4 user stories:** 35, including the stories carried forward from Part 3
- **User story implementation:** All 66 recorded as completed under the project backlog accounting
- **Wow factors:** CampMatch and Rolling Lottery
- **Backend:** Firebase Authentication, Cloud Firestore, Firebase Storage and scheduled Firebase Cloud Functions
- **Architecture:** Kotlin, Jetpack Compose, MVVM, repository interfaces and fake implementations for testing
- **Documentation:** CRC cards, UML class diagrams, sprint plans, meeting logs, work distribution, product backlog and automated Dokka documentation
- **Final integration branch:** `main`
- **Final feature integration date:** November 30, 2026

All seven team members contributed to the implementation and final integration of Quadle Trails. The final sprint focused on completing the remaining user stories, improving application usability, integrating both wow factors, fixing cross-feature bugs and preparing the project for submission.

See the [Work Distribution](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Work-distribution) page for individual contributions, the [Product Backlog & Project Board](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Product-Backlog-&-Project-Board) for user story completion, and the [Pull Requests](https://github.com/cmput301f26-quadle/quadle-trails/pulls) page for implementation history.
