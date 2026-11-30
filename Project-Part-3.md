# Project Part 3

Halfway checkpoint delivery (`31` user stories, `74` story points merged on `main` with unit and UI tests).

## What Was Done
- **Search & Discovery:** Keyword search, location/date/guest filtering, summary cards, and campsite details.
- **Campsite Management:** Register/edit campsites with tags, availability calendar, map picker, and owner campsite views.
- **Lottery Setup:** Lottery creation/editing wizard with registration/booking windows, winner counts, and optional waitlist capacity.
- **Waitlist & Rules Agreement:** Joining/leaving lottery waitlists, live entrant lists, and mandatory campsite rules acceptance.
- **Identity, Profile & Roles:** Passwordless device identification, profile editing/deletion, and multi-role mode switching.
- **Admin, Ratings & Policy:** App policy/guidelines screens, campsite rating flow, browsing profiles/campsites, and campsite/profile removal.

## Work Distribution

| Name | GitHub | Category | User stories | Files / folders |
|---|---|---|---|---|
| Neaz | NeazMZ06 | Search & Discovery | 01.01.01–01.01.05 | `ui/discovery/` |
| Ibrahim | ibr2309 | Campsite Management | 02.01.01–02.01.04, 02.03.01 | `ui/campsite/`, Firestore `CampsiteRepository` |
| Skanda | skandarajeev | Lottery Setup | 02.04.01–02.04.07 | `ui/lottery/`, Firestore `LotteryRepository` |
| Chitkarsh | chitkarshrathi | Waitlist | 01.01.06, 01.02.01, 01.02.02, 02.09.01, 02.11.01 | `ui/waitlist/` (incl. `JoinLotterySection`, `RulesAgreementDialog`), Firestore `WaitlistRepository` |
| Aarav | aarav-kapoor-cs | Identity, Profile & Roles | 01.07.03, 01.08.01, 01.09.01, 03.11.01 | `ui/profile/`, `data/fake/CurrentUser.kt`, Firestore `UserRepository` |
| Zainab | zsaghir | Admin, Ratings & Policy | 01.11.01, 01.13.01, 03.04.01, 03.05.01 | `ui/admin/` (incl. `RatingSection`), Firestore `RatingRepository` |

## Links
- **[Sprint Planning](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Sprint-Planning)**
- **[CRC Cards](https://github.com/cmput301f26-quadle/quadle-trails/wiki/CRC-Cards)**
- **[Unit Tests](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/Trails/app/src/test/java/com/example/trails)** | **[UI (Intent) Tests](https://github.com/cmput301f26-quadle/quadle-trails/tree/main/Trails/app/src/androidTest/java/com/example/trails)**