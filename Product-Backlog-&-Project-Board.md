# Product Backlog & Estimations

All user stories for the Campsite Reservation System, grouped by release phase and sorted by **risk level** (high first) then **story points**. Stories in progress are tracked on our [project board](https://github.com/orgs/cmput301f26-quadle/projects/2). This backlog is not final; estimations will evolve as the project progresses.

## How we estimated

### Story points (Fibonacci: 1, 2, 3, 5, 8)
Each member estimated every story independently (planning poker); we discussed outliers and agreed on one value.

| Points | Complexity | Unknowns / risk | Effort |
|---|---|---|---|
| 1 | Almost none | None | Less than 2 hours |
| 2 | Little | Almost none | About half a day |
| 3 | Some | Some | Up to two days |
| 5 | Significant | Few known answers | A few days |
| 8 | High | Many unknowns | About a week; split into smaller tasks |

### Risk level (Likelihood × Impact)
**Likelihood:** Chance the story goes wrong or takes longer than estimated (e.g., new tech like Firebase, QR, FCM; concurrency; dependencies).
**Impact:** Consequence if it fails or is late (Major = core flow/blocker; Moderate = important feature; Minor = isolated).

| Likelihood \ Impact | Minor | Moderate | Major |
|---|---|---|---|
| **Likely** | Medium | High | High |
| **Possible** | Low | Medium | High |
| **Unlikely** | Low | Low | Medium |

## Summary
| Release Phase | Stories | Story points |
|---|---|---|
| Project Part 3 (Halfway) | 30 | 78 |
| Project Part 4 (Final) | 30 | 77 |
| **Total** | **60** | **155** |

---

## Project Part 3 (Half-Way Checkpoint)
**Goal:** A working vertical slice including device identity, campsite/lottery creation, QR code generation/scanning, waitlist entry, the automatic draw, win/lose notifications, and basic admin moderation.

| # | User Story | Description | Pts | Likelihood | Impact | Risk | Risk Rationale |
|---|---|---|---|---|---|---|---|
| 1 | **US 02.05.01** | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 8 | Likely | Major | High | Needs a scheduled trigger (Cloud Functions or client check), fair random selection and redraws. |
| 2 | **US 01.03.01** | As an entrant, I want to receive a notification when I win the campsite lottery. | 5 | Likely | Major | High | Push notifications (FCM) are new to the team and may need a backend trigger; core to the lottery flow. |
| 3 | **US 02.01.02** | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | 5 | Likely | Moderate | High | Map location picker and image upload (Firebase Storage) are both new technologies. |
| 4 | **US 02.04.01** | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 5 | Possible | Major | High | Introduces the Lottery model; core of the whole app. |
| 5 | **US 01.02.01** | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | Possible | Major | High | Core lottery feature; must prevent duplicate joins and respect capacity under concurrent writes. |
| 6 | **US 01.09.01** | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | 3 | Possible | Major | High | Every other story depends on user identity; device ID approach must be decided early. |
| 7 | **US 01.12.01** | As an entrant, I want to view campsite details by scanning the promotional QR code. | 3 | Possible | Major | High | Camera permissions and a scanning library are new; key entry point of the app. |
| 8 | **US 02.01.01** | As a campsite owner, I want to register my campsite with the app. | 3 | Possible | Major | High | Defines the Campsite data model everything else builds on. |
| 9 | **US 02.02.01** | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 3 | Possible | Major | High | QR library and a stable link/ID format are needed; scanning depends on it. |
| 10 | **US 03.11.01** | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | 3 | Possible | Major | High | The role model (one user, many roles) must be designed up front. |
| 11 | **US 01.08.01** | As an entrant, I want to delete my profile. | 3 | Possible | Moderate | Medium | Cascading cleanup of waitlist entries, reservations and images. |
| 12 | **US 03.01.01** | As an admin, I want to remove registered campsites. | 3 | Possible | Moderate | Medium | Cascading deletes of lotteries, waitlists and reservations. |
| 13 | **US 03.02.01** | As an admin, I want to remove profiles. | 3 | Possible | Moderate | Medium | Cascading deletes; shares logic with US 01.08.01. |
| 14 | **US 01.01.05** | As an entrant, I want to see details of a campsite. | 2 | Unlikely | Major | Medium | Simple screen, but QR scanning, lottery joining and booking all depend on it. |
| 15 | **US 01.01.06** | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | Possible | Moderate | Medium | Must correctly detect whether a lottery is active (registration period, capacity). |
| 16 | **US 02.04.03** | As a campsite owner, I want to set a registration period. | 2 | Unlikely | Major | Medium | Date validation is simple, but the automatic draw depends on it. |
| 17 | **US 01.01.03** | As an entrant, I want to see a list of campsites based on my filters. | 2 | Unlikely | Moderate | Low | Standard RecyclerView + adapter; well understood. |
| 18 | **US 01.02.02** | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | Unlikely | Moderate | Low | Delete of a waitlist entry; low complexity once joining works. |
| 19 | **US 01.03.02** | As an entrant, I want to receive a notification when I lose the campsite lottery. | 2 | Unlikely | Moderate | Low | Reuses the win-notification mechanism. |
| 20 | **US 01.07.03** | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | 2 | Unlikely | Moderate | Low | Form + validation + Firestore update. |
| 21 | **US 02.01.03** | As a campsite owner, I want to update details about my campsite. | 2 | Unlikely | Moderate | Low | Reuses the create form. |
| 22 | **US 02.04.04** | As a campsite owner, I want to set a booking period. | 2 | Unlikely | Moderate | Low | Date range field + validation. |
| 23 | **US 02.04.07** | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | 2 | Possible | Minor | Low | Race condition when the last spot is taken concurrently. |
| 24 | **US 02.09.01** | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 2 | Unlikely | Moderate | Low | Query waitlist entries joined with profiles. |
| 25 | **US 01.01.04** | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | 1 | Unlikely | Minor | Low | Display-only list item layout. |
| 26 | **US 02.01.04** | As a campsite owner, I want to view details of my campsite. | 1 | Unlikely | Minor | Low | Reuses the details screen. |
| 27 | **US 02.03.01** | As a campsite owner, I want to view a list of my campsites. | 1 | Unlikely | Moderate | Low | Filtered list by owner ID. |
| 28 | **US 02.04.05** | As a campsite owner, I want to set the number of lottery winners. | 1 | Unlikely | Moderate | Low | Single numeric field used by the draw. |
| 29 | **US 03.04.01** | As an admin, I want to browse campsites. | 2 | Unlikely | Moderate | Low | Reuses the campsite list adapter; new work is an admin-only screen. 
| 30 | **US 03.05.01** | As an admin, I want to browse profiles. | 2 | Unlikely | Moderate | Low | New list of all users with no existing screen to reuse; reading every profile must be limited to admins. 
---

## Project Part 4 (Final Release)
**Goal:** Complete the remaining user stories including search functionality, post-win booking resolution, CSV generation, multi-campsite lotteries, and advanced administrative moderation.

| # | User Story | Description | Pts | Likelihood | Impact | Risk | Risk Rationale |
|---|---|---|---|---|---|---|---|
| 31 | **US 01.01.02** | As an entrant, I want to filter campsites by location, date, and number of guests. | 5 | Likely | Moderate | High | Combining date-range, location and capacity filters hits Firestore compound-query limits. |
| 32 | **US 01.04.02** | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | 5 | Likely | Moderate | High | Multi-campsite lotteries complicate the data model and the booking screen. |
| 33 | **US 02.04.02** | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | 5 | Likely | Moderate | High | One-to-many lottery model is harder to query and display. |
| 34 | **US 01.04.01** | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | 3 | Possible | Major | High | Availability must reflect bookings made by other winners in real time (first-come first-served). |
| 35 | **US 02.12.01** | As a campsite owner, I want to message a user who is reserving my campsite. | 5 | Likely | Minor | Medium | Real-time messaging is a new feature area; not core to the lottery. |
| 36 | **US 01.01.01** | As an entrant, I want to search for campsites. | 3 | Possible | Moderate | Medium | Firestore has no full-text search; needs a workaround (prefix/keyword arrays or client-side filtering). |
| 37 | **US 01.07.01** | As an entrant, I want to cancel my campsite reservation. | 3 | Possible | Moderate | Medium | Must release booked dates consistently so others can book them. |
| 38 | **US 02.04.06** | As a campsite owner, I want to update my campsite lottery listing. | 3 | Possible | Moderate | Medium | Edits after entrants have joined need rules (e.g., cannot shrink below current waitlist). |
| 39 | **US 02.06.01** | As a campsite owner, I want to view the currently booked dates for my campsite. | 3 | Possible | Moderate | Medium | Calendar view component is new to the team. |
| 40 | **US 02.08.01** | As a campsite owner, I want to reject a reservation. | 3 | Possible | Moderate | Medium | Must free dates, mark refund and notify the entrant. |
| 41 | **US 02.10.01** | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | 3 | Possible | Moderate | Medium | Bulk notifications; depends on notification infrastructure. |
| 42 | **US 03.07.01** | As an admin, I want to remove campsite owners that violate app policy. | 5 | Possible | Moderate | Medium | Largest cascade: the owner's campsites, lotteries, waitlists and images, plus notifying and refunding entrants with active reservations. Reuses US 03.01.01 and 03.02.01 logic. |
| 43 | **US 01.05.02** | As an entrant, I want to receive reservation by notification or downloadable CSV. | 3 | Possible | Minor | Low | CSV export needs Android file/share APIs and storage permissions. |
| 44 | **US 01.13.01** | As an entrant, I want to give a rating for a campsite. | 3 | Possible | Minor | Low | Needs one-rating-per-entrant rule and a maintained average. |
| 45 | **US 03.06.01** | As an admin, I want to browse uploaded images so I can remove them if necessary. | 3 | Possible | Minor | Low | Firebase Storage can't list files with their owners, so every upload must also be recorded in Firestore (depends on US 02.01.02 and profile images). Minor: only enables image removal. |
| 46 | **US 01.04.03** | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | 2 | Unlikely | Moderate | Low | Status change; may trigger a replacement draw handled by US 02.05.01. |
| 47 | **US 01.05.01** | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | Unlikely | Moderate | Low | Reuses notification infrastructure. |
| 48 | **US 01.06.01** | As an entrant, I want to view a list of my active reservations. | 2 | Unlikely | Moderate | Low | Filtered Firestore query + list. |
| 49 | **US 01.07.02** | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | 2 | Unlikely | Minor | Low | Reuses US 01.05.01/01.05.02 mechanisms. |
| 50 | **US 02.07.01** | As a campsite owner, I want to view a list of active reservations. | 2 | Unlikely | Moderate | Low | Filtered list. |
| 51 | **US 02.10.02** | As a campsite owner, I want to view a list of all notifications I have sent. | 2 | Unlikely | Minor | Low | Requires notifications to be logged when sent. |
| 52 | **US 03.03.01** | As an admin, I want to remove images. | 2 | Possible | Minor | Low | Two steps that can fail separately: delete the file from Firebase Storage and clear its link on the campsite or profile; a half-finished delete leaves a broken image. |
| 53 | **US 03.08.01** | As an admin, I want to review logs of all notifications. | 2 | Possible | Minor | Low | Read-only list, but only works if every notification is saved (sender, recipient, type, time) from the first notification story, US 01.03.01. Admin-only feature. |
| 54 | **US 03.12.01** | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 2 | Possible | Minor | Low | Read-only list over stored messages; blocked until owner messaging (US 02.12.01, Medium risk) works. Admin-only feature. |
| 55 | **US 01.06.02** | As an entrant, I want to view a list of my past reservations. | 1 | Unlikely | Minor | Low | Same list as active reservations with a different date filter. |
| 56 | **US 01.10.01** | As an entrant, I want to opt out of receiving notifications. | 1 | Unlikely | Minor | Low | Profile flag checked before sending. |
| 57 | **US 01.11.01** | As an entrant, I want to see the app policy and guidelines. | 1 | Unlikely | Minor | Low | Static content screen. |
| 58 | **US 02.07.02** | As a campsite owner, I want to view a list of past reservations. | 1 | Unlikely | Minor | Low | Same list, different filter. |
| 59 | **US 02.07.03** | As a campsite owner, I want to view a list of cancelled reservations. | 1 | Unlikely | Minor | Low | Same list, different filter. |
| 60 | **US 02.11.01** | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 1 | Unlikely | Minor | Low | Checkbox gate in the booking flow. |