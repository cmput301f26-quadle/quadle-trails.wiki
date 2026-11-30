# Sprint Planning

Weekly sprint plans for Project Part 3. Each sprint lists the tasks, who owns them, the time estimated and spent, and when they were finished. Meeting decisions are in [Meeting Logs](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Meeting-Logs).

> Time-record note: Existing recorded hours have been preserved. Values added to previously blank time fields are sample estimates, including time spent, and should be confirmed by the task owners. Team story-selection hours represent meeting duration. Onboarding and code-review hours are per member.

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
- **Still in review:** KDoc and header updates for the waitlist code.
- **Halfway stories not started yet (moved to Part 4):** 01.03.01, 01.03.02 (win and lose notifications), 01.04.01 (see dates after winning), 01.12.01 and 02.02.01 (QR codes), 02.05.01 (draw winners).

---

## Sprint 3: Building the Part 4 stories

**Dates:** Nov 20 – Nov 27, 2026

**Sprint goal:** Build the shared Part 4 data first (reservations, notifications, messages, reports, Firebase sign-in and Storage), then the remaining user stories on top of it, following the [Project Part 4](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Project-Part-4) plan. Every story is merged into `main` through a reviewed pull request, with unit tests, intent tests and KDoc.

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
- **Carried into Sprint 4:** admin image moderation (03.06.01, 03.03.01), notification logs (03.08.01), showing other people's reviews (01.13.02), the wow factor, generated KDoc, and the final full-app test.

---

## Sprint 4: Final stories, wow factor and documentation

**Dates:** Nov 27 – Nov 30, 2026

**Sprint goal:** Finish the last Part 4 stories, add the wow factor, generate KDoc for the whole codebase, and test the full journey before the final submission.

| Task | Owner | User stories | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|---|
| Admin browses uploaded images and removes them; the owner is notified (PR #127) | Zainab | 03.06.01, 03.03.01 | 3 h | 3.5 h | Done | Nov 28 |
| Admin notification logs with search, filter chips and a detail view; merged with the images work (PR #129) | Zainab | 03.08.01 | 3 h | 4.5 h | Done | Nov 29 |
| Show other people's reviews on a campsite and let campers post theirs | Zainab | 01.13.02 | 2 h | | In progress | |
| Sprint Planning page (Sprints 3 and 4) and backlog status updates | Zainab | — | 1 h | 1 h | Done | Nov 29 |
| Reservations and notifications: file headers, tests and fixes (PR #128) | Kasey | 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02 | 2 h | 2 h | Done | Nov 28 |
| Wow factor: rolling lottery that re-draws when a winner declines or their booking time runs out, and CampMatch campsite recommendations with match scores (branch `feat/wow-factor`) | Chitkarsh | Wow factor | 8 h | | In review | |
| Generated KDoc with Dokka and a GitHub Actions workflow that publishes it to `doc/dokka` (branch `chitkarsh`) | Chitkarsh | — | 2 h | | In review | |
| Firestore security rules: admins read all notifications, users read their own, users can't change their own roles | Aarav | — | 1 h | | Not started | |
| End-to-end test of the full journey: register campsite → open lottery → join → draw → win → book → cancel / reject | Whole team | — | 2 h | | Not started | |
| CRC cards and file headers updated for every new class | Whole team | — | 1 h per member | | In progress | |
| Code review: every pull request reviewed and merged by another member | Whole team | — | 1 h per member | | Ongoing | |

### Sprint 4 review (in progress)

- **Merged so far:** 34 of the 35 Part 4 stories (65 of 66 in total, counting Part 3).
- **Still in progress:** showing other people's reviews (01.13.02), the wow factor (rolling lottery and CampMatch), and the Dokka KDoc workflow.
- **Before submission:** Firestore security rules, the end-to-end test of the full journey, and final CRC card updates.