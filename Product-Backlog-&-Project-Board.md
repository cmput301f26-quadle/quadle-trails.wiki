# Product Backlog & Estimations

All 60 user stories for the campsite lottery reservation app, listed in user story order. Halfway = Yes marks the stories planned for the halfway checkpoint (Project Part 3).

## How we estimated

**Story points (Fibonacci: 1, 2, 3, 5, 8).** Each member estimated every story independently (planning poker); we discussed outliers and agreed on one value.

**Risk (Low, Medium, High).** Based on how likely the story is to go wrong or run late (new technology, dependencies) and how much it would hurt the core lottery flow if it did.

**Halfway (Yes / No).** Yes means the story is planned for the halfway checkpoint (Project Part 3). A story is Yes if it is part of the core lottery flow (owner registers a campsite and opens a lottery, entrant finds it and joins, the system draws winners and notifies them, and winners see the dates they can reserve), if other stories depend on it, or if it is high risk and part of that core flow, so problems show up early. Filtering, multi-campsite lotteries, reservation management, and messaging come after halfway. Everything else is No and is planned for the final release (Project Part 4).

**Revision (Nov 6, 2026).** The TA confirmed we can adjust our user stories (Meeting 3), so we revised the halfway set to match the work actually delivered in Sprint 2:
- **Moved to Part 4:** US 01.03.01, 01.03.02 (win and lose notifications), US 01.04.01 (see dates after winning), US 01.12.01, 02.02.01 (QR codes), and US 02.05.01 (automatic draw). The draw and notifications depend on each other and on Firestore lotteries, so we will build them together in Part 4.
- **Moved into the halfway set:** US 01.01.01–01.01.03 (search and filter), US 01.11.01 (app policy), US 01.13.01 (rating), US 02.04.06 (update a lottery), and US 02.11.01 (rules agreement), which were finished early.

**Status (Done / Awaiting merge / Not started).** Progress of each story at the Project Part 3 checkpoint. Done means merged into `main`; Awaiting merge means the code and tests are written on a feature branch and the pull request has not been merged yet.

**Totals:** 60 stories, 159 points. Halfway: 31 stories, 74 points (was 30 stories, 80 points before the Nov 6 revision).

## Backlog

| # | Story | Points | Risk | Halfway | Status |
|---|---|---|---|---|---|
| 1 | US 01.01.01 Search for campsites | 3 | Medium | Yes | Done |
| 2 | US 01.01.02 Filter campsites by location, date, and number of guests | 5 | High | Yes | Done |
| 3 | US 01.01.03 See a list of campsites based on my filters | 2 | Low | Yes | Done |
| 4 | US 01.01.04 See campsite summary information including name, location, maximum occupancy, and rating | 1 | Low | Yes | Done |
| 5 | US 01.01.05 See details of a campsite | 2 | Medium | Yes | Done |
| 6 | US 01.01.06 Join an active lottery from the campsite details screen | 2 | Medium | Yes | Done |
| 7 | US 01.02.01 Join the waiting list for a campsite lottery | 3 | High | Yes | Done |
| 8 | US 01.02.02 Leave the waiting list for a campsite lottery | 2 | Low | Yes | Done |
| 9 | US 01.03.01 Receive a notification when I win the campsite lottery | 5 | High | No | Not started |
| 10 | US 01.03.02 Receive a notification when I lose the campsite lottery | 2 | Low | No | Not started |
| 11 | US 01.04.01 After winning, see the available dates I can reserve the campsite for | 3 | High | No | Not started |
| 12 | US 01.04.02 After winning a multi-campsite lottery, choose which campsite and dates to reserve | 5 | High | No | Not started |
| 13 | US 01.04.03 After winning, decline the reservation if I changed my mind or none of the remaining dates work | 2 | Low | No | Not started |
| 14 | US 01.05.01 Receive confirmation of my campsite reservation | 2 | Low | No | Not started |
| 15 | US 01.05.02 Receive reservation by notification or downloadable CSV | 3 | Low | No | Not started |
| 16 | US 01.06.01 View a list of my active reservations | 2 | Low | No | Not started |
| 17 | US 01.06.02 View a list of my past reservations | 1 | Low | No | Not started |
| 18 | US 01.07.01 Cancel my campsite reservation | 3 | Medium | No | Not started |
| 19 | US 01.07.02 Receive confirmation of my campsite cancellation by notification or downloadable CSV | 2 | Low | No | Not started |
| 20 | US 01.07.03 Update my personal information, such as name, email, and phone number, on my profile | 2 | Low | Yes | Awaiting merge |
| 21 | US 01.08.01 Delete my profile | 3 | Medium | Yes | Awaiting merge |
| 22 | US 01.09.01 Be identified by my device, so that I do not have to use a username and password | 3 | High | Yes | Awaiting merge |
| 23 | US 01.10.01 Opt out of receiving notifications | 1 | Low | No | Not started |
| 24 | US 01.11.01 See the app policy and guidelines | 1 | Low | Yes | Awaiting merge |
| 25 | US 01.12.01 View campsite details by scanning the promotional QR code | 3 | High | No | Not started |
| 26 | US 01.13.01 Give a rating for a campsite | 3 | Low | Yes | Done |
| 27 | US 02.01.01 Register my campsite with the app | 3 | High | Yes | Done |
| 28 | US 02.01.02 Provide campsite details (name, location, amenities, occupancy, map, image, tags) | 5 | High | Yes | Done |
| 29 | US 02.01.03 Update details about my campsite | 2 | Low | Yes | Done |
| 30 | US 02.01.04 View details of my campsite | 1 | Low | Yes | Done |
| 31 | US 02.02.01 Generate a unique QR code that links to the campsite details | 3 | High | No | Not started |
| 32 | US 02.03.01 View a list of my campsites | 1 | Low | Yes | Done |
| 33 | US 02.04.01 List my campsite in a lottery for a certain period | 5 | High | Yes | Done |
| 34 | US 02.04.02 List multiple campsites in a lottery for a certain period | 5 | High | No | Not started |
| 35 | US 02.04.03 Set a registration period | 2 | Medium | Yes | Done |
| 36 | US 02.04.04 Set a booking period | 2 | Low | Yes | Done |
| 37 | US 02.04.05 Set the number of lottery winners | 1 | Low | Yes | Done |
| 38 | US 02.04.06 Update my campsite lottery listing | 3 | Medium | Yes | Done |
| 39 | US 02.04.07 Optionally set a capacity for my lottery waitlist | 2 | Low | Yes | Done |
| 40 | US 02.05.01 Automatically draw winners after the registration period ends | 8 | High | No | Not started |
| 41 | US 02.06.01 View the currently booked dates for my campsite | 3 | Low | No | Not started |
| 42 | US 02.07.01 View a list of active reservations | 3 | Low | No | Not started |
| 43 | US 02.07.02 View a list of past reservations | 1 | Low | No | Not started |
| 44 | US 02.07.03 View a list of cancelled reservations | 1 | Low | No | Not started |
| 45 | US 02.08.01 Reject a reservation | 3 | Medium | No | Not started |
| 46 | US 02.09.01 View a list of entrants who have joined the waitlist for my campsite lottery | 3 | Medium | Yes | Done |
| 47 | US 02.10.01 Send notifications to entrants who have joined the waitlist for my campsite lottery | 5 | High | No | Not started |
| 48 | US 02.10.02 View a list of all notifications I have sent | 2 | Low | No | Not started |
| 49 | US 02.11.01 Entrants confirm that they have read the campsite rules and policies before confirming their reservation | 1 | Low | Yes | Done |
| 50 | US 02.12.01 Message a user who is reserving my campsite | 5 | High | No | Not started |
| 51 | US 03.01.01 Remove registered campsites | 3 | Medium | Yes | Done |
| 52 | US 03.02.01 Remove profiles | 3 | Medium | Yes | Done |
| 53 | US 03.03.01 Remove images | 2 | Low | No | Not started |
| 54 | US 03.04.01 Browse campsites | 1 | Low | Yes | Done |
| 55 | US 03.05.01 Browse profiles | 1 | Low | Yes | Done |
| 56 | US 03.06.01 Browse uploaded images so I can remove them if necessary | 3 | Low | No | Not started |
| 57 | US 03.07.01 Remove campsite owners that violate app policy | 3 | Medium | No | Not started |
| 58 | US 03.08.01 Review logs of all notifications | 2 | Low | No | Not started |
| 59 | US 03.11.01 Be a campsite owner and/or entrant with my admin profile | 3 | High | Yes | Awaiting merge |
| 60 | US 03.12.01 Review logs of all messages from campsite owners to entrants who reserved their campsite | 2 | Low | No | Not started |