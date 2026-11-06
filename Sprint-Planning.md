# Sprint Planning

Weekly sprint plans for Project Part 3. Each sprint lists the tasks, who owns them, the time estimated and spent, and when they were finished. Meeting decisions are in [Meeting Logs](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Meeting-Logs).

---

## Sprint 1: Planning and project skeleton
**Dates:** Oct 26 – Nov 1, 2026

**Sprint goal:** Turn the Part 2 design (backlog, CRC cards, storyboards) into a runnable app skeleton, so every member can build their Part 3 stories in their own package without merge conflicts.

| Task | Owner | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|
| Choose the 30 halfway stories and split them by category (Discovery, Campsite management, Lottery, Waitlist, Identity/Profile, App shell & Admin) | Whole team | | | Done | Oct 22 (Meeting 3) |
| Build the project skeleton: Kotlin + Jetpack Compose app, theme, data models from the CRC cards, repository interfaces with fake versions and sample data, `AppContainer`, navigation split per package, placeholder screens with an owner header on every file | Zainab | | | Done | Oct 26 |
| Align the skeleton with the wiki (class names match the CRC cards, screens match the storyboards) | Zainab | | | Done | Oct 26 |
| Review and merge the skeleton (PR #61) | Chitkarsh | | | Done | Oct 27 |
| Meet the TA: sprint plans, aim for 31 stories as a buffer, approve the wow factor options | Chitkarsh | | | Done | Oct 29 (Meeting 4) |
| Pull the skeleton, create a feature branch and read their own package before Sprint 2 | Each member | | | Done | Nov 1 |

### Sprint 1 review
- **Finished:** the skeleton is on `main`. Every package has an owner, so members can work in parallel.
- **Carried into Sprint 2:** all user story implementation (first story commits on Nov 3).
- **Decided for Sprint 2:** complete 31 stories (one extra as a buffer), with unit tests, intent tests and KDoc for every class.


---

# Sprint Planning

Weekly sprint plans for Project Part 3. Each sprint lists the tasks, who owns them, the time estimated and spent, and when they were finished. Meeting decisions are in [Meeting Logs](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Meeting-Logs).

---

## Sprint 1: Planning and project skeleton
**Dates:** Oct 26 – Nov 1, 2026

**Sprint goal:** Turn the Part 2 design (backlog, CRC cards, storyboards) into a runnable app skeleton, so every member can build their Part 3 stories in their own package without merge conflicts.

| Task | Owner | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|
| Choose the 30 halfway stories and split them by category (Discovery, Campsite management, Lottery, Waitlist, Identity/Profile, App shell & Admin) | Whole team | | | Done | Oct 22 (Meeting 3) |
| Build the project skeleton: Kotlin + Jetpack Compose app, theme, data models from the CRC cards, repository interfaces with fake versions and sample data, `AppContainer`, navigation split per package, placeholder screens with an owner header on every file | Zainab | 4 h | 6 h | Done | Oct 26 |
| Align the skeleton with the wiki (class names match the CRC cards, screens match the storyboards) | Zainab | 1 h | 1 h | Done | Oct 26 |
| Review and merge the skeleton (PR #61) | Chitkarsh | | | Done | Oct 27 |
| Meet the TA: sprint plans, aim for 31 stories as a buffer, approve the wow factor options | Chitkarsh | | | Done | Oct 29 (Meeting 4) |
| Pull the skeleton, create a feature branch and read their own package before Sprint 2 | Each member | | | Done | Nov 1 |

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
| Switch the app's campsites, lotteries and waitlists to Firestore (PR #93) | Ibrahim | — | | | Done | Nov 6 |
| Bottom navigation bar with Figma icons, mode-based Home and Settings (PR #69) | Zainab | App shell | 3 h | 5 h | Done | Nov 5 |
| Admin: browse campsites (PR #74) | Zainab | 03.04.01 | 2 h | 2.5 h | Done | Nov 5 |
| Admin: browse profiles and view one profile (PR #75) | Zainab | 03.05.01 | 2 h | 2 h | Done | Nov 5 |
| Rate a campsite from the details page (PR #77) | Zainab | 01.13.01 | 3 h | 3 h | Done | Nov 6 |
| Admin: remove a campsite, with its lotteries and waitlist entries (PR #84) | Zainab | 03.01.01 | 2 h | 2 h | Done | Nov 6 |
| Admin: remove a profile, with the user's waitlist entries and campsites (PR #86) | Zainab | 03.02.01 | 2 h | 1.5 h | Done | Nov 6 |
| App policy and camping guidelines screens (PRs #88, #92) | Zainab | 01.11.01 | 1 h | 1.5 h | Done | Nov 6 |
| App shell polish: admin home with live counts, empty Notifications / Messages tabs, shared top bar on admin screens (PR #92) | Zainab | App shell | 1.5 h | 1 h | Done | Nov 6 |
| Sprint Planning wiki page and backlog updates | Zainab | — | 1 h | 1 h | Done | Nov 6 |
| Waitlist: join and leave from campsite details, rules agreement, owner's waitlist entrants list (PR #71) | Chitkarsh | 01.01.06, 01.02.01, 01.02.02, 02.09.01, 02.11.01 | | | Done | Nov 5 |
| Shared top bar for all screens (PR #81) | Chitkarsh | App shell | | | Done | Nov 6 |
| Waitlist screen loads entries from Firestore (PR #90) | Chitkarsh | 01.02.01, 02.09.01 | | | Done | Nov 6 |
| KDoc, descriptions and file headers for the waitlist code | Chitkarsh | — | | | In review | |
| Campsite summary card and campsite details screen (PRs #72, #73) | Neaz | 01.01.04, 01.01.05 | 2h | 3h | Done | Nov 5 |
| Search, filter and filtered list of campsites, with UI tests (PRs #79, #80) | Neaz | 01.01.01, 01.01.02, 01.01.03 | 2h | 3h | Done | Nov 6 |
| Filter page updates, bug fixes and documentation (PRs #82, #83, #85) | Neaz | 01.01.02, 01.01.03 | 2h | 2h | Done | Nov 6 |
| Lottery form rules, date helpers, date range sheet and sample lottery data | Skanda | 02.04.01, 02.04.03, 02.04.04 | | | Done | Nov 5 |
| New lottery wizard, edit lottery, lottery details, delete an empty lottery, Lotteries tab on Hosting (PR #78) | Skanda | 02.04.01 – 02.04.07 | | | Done | Nov 6 |
| UI tests for the lottery screens (PR #89) | Skanda | 02.04.01 – 02.04.07 | | | Done | Nov 6 |
| Device identity with Welcome / Welcome back on launch, edit profile, delete profile, mode pill and switching between admin / owner / entrant (PR #91) | Aarav | 01.09.01, 01.07.03, 01.08.01, 03.11.01 | | | Done | Nov 6 |
| Code review: every pull request was reviewed and merged by another member | Whole team | — | | | Done | Ongoing |

### Sprint 2 review
- **Merged:** 32 user stories, above the 31-story target from Meeting 4, plus the app shell (bottom navigation, theme, shared top bar, admin home).
- **Storage:** campsites, lotteries and waitlists now use Firestore; users and ratings still use the fake repositories (Firestore versions planned for Part 4).
- **Still in review:** KDoc and header updates for the waitlist code.
- **Halfway stories not started yet (moved to Part 4):** 01.03.01, 01.03.02 (win and lose notifications), 01.04.01 (see dates after winning), 01.12.01 and 02.02.01 (QR codes), 02.05.01 (draw winners).