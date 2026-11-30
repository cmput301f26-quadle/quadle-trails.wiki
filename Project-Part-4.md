# Part 4 Plan

This page is our plan for the final release (Project Part 4). It covers:

1. [Where we are](#where-we-are): what is done and what is left
2. [Part 3 stories with unfinished parts](#part-3-stories-with-unfinished-parts): stories marked Done that still have gaps to close
3. [Part 4 stories explained](#part-4-stories-explained): what each remaining feature is and what it depends on
4. [Who does what](#who-does-what): every story and fix, with its owner

Everything here is based on the [Product Backlog](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Product-Backlog-&-Project-Board) and on the code on `main` as of Nov 20, 2026 (updated to reflect final Part 4 & Wow Factor completion).

**Welcome to our new team member, Kasey!** Her part of the plan is under [Kasey: getting started](#4-my-reservations-kasey-13-points--done).

---

## Where we are

| | Stories | Points | Status |
|---|---|---|---|
| Done in Part 3 (merged on `main`, with tests) | 31 | 74 | Done |
| Part 4 stories from the original backlog | 29 | 85 | Done |
| **New stories added for Part 4** | **6** | **17** | **Done** |
| **Total Part 4 scope** | **35** | **102** | **Done** |
| Total | 66 | 176 | Done |

*(Plus the bonus **Wow Factor** features — **CampMatch** and **Rolling Lottery** — implemented by Chitkarsh, with Ibrahim assisting on bug fixes and merge conflicts: **Done**.)*

### New user stories for Part 4

Six stories were added to the backlog for the final release (all now **Done**):

| # | Story | Points | Risk | Status |
|---|---|---|---|---|
| 61 | US 01.08.02 As an entrant, I want to add, update, or remove my profile image | 3 | Medium | Done |
| 62 | US 01.13.02 As an entrant, I want to post a review for a campsite | 2 | Low | Done |
| 63 | US 01.14.01 As an entrant, I want to message the campsite owner for a reservation that I have | 3 | Medium | Done |
| 64 | US 02.04.08 As a campsite owner, I want to list multiple campsites with other campsite owners in a lottery for a certain period | 5 | High | Done |
| 65 | US 03.09.01 As an admin, I want to remove campsite ratings that violate app policy | 2 | Low | Done |
| 66 | US 03.10.01 As an admin, I want to remove campsite reviews that violate app policy | 2 | Low | Done |

---

## Part 3 stories with unfinished parts

These Part 3 stories had remaining dependencies on Part 4 features; those gaps were closed in Part 4:

| Story | What worked in Part 3 | Part 4 gap closed | Owner | Status |
|---|---|---|---|---|
| **US 01.09.01** Be identified by my device | The app recognizes the device and shows Welcome / Welcome back | Switch profiles to `FirestoreUserRepository` and wire Welcome back links ("Manage profile", "App policy") | Aarav | Done |
| **US 01.07.03** Update my personal information | Name, email and phone can be edited | Persist profile edits in Firestore and wire "Change photo" (US 01.08.02) | Aarav (photo: Ibrahim, US 01.08.02) | Done |
| **US 01.08.01** Delete my profile | The profile is deleted, with its waitlist entries | Persist deletion in Firestore and remove reservations | Aarav | Done |
| **US 03.11.01** Switch between admin, owner and camper | Mode pill and Choose a mode screen work | Add mode pill on Admin home screen and fix bottom bar highlight on Device profile / Choose a mode | Zainab | Done |
| **US 02.01.02** Provide campsite details | All details, tags, map pin and availability can be entered | Enable Firebase Storage photo upload | Ibrahim | Done |
| **US 02.01.04** View details of my campsite | The owner's campsite page shows all details and the availability calendar | Show booked days on the calendar (US 02.06.01), dynamic publish state, and real QR code card (US 02.02.01) | Ibrahim (QR: Neaz) | Done |
| **US 02.04.06** Update my lottery listing | Edit, delete and the lottery details page work | List winners on the lottery details page once the draw runs (US 02.05.01) | Skanda | Done |
| **US 02.11.01** Confirm the campsite rules | Entrants must agree to the rules before **joining the waitlist** | Add mandatory rules agreement before **confirming a reservation** | Chitkarsh | Done |
| **US 01.13.01** Rate a campsite | Stars, optional review, edit your rating, live average | Persist ratings in Firestore, restrict rating to campers who stayed, and list reviews (US 01.13.02) | Zainab | Done |
| **US 03.01.01** Remove campsites | Removes the campsite, its lotteries and waitlist entries | Cancel reservations, notify guests, and clean up ratings | Zainab | Done |
| **US 03.02.01** Remove profiles | Removes the user, their waitlist entries and their campsites | Cancel reservations, notify guests, and clean up ratings | Zainab | Done |
| **US 03.04.01** Browse campsites | Searchable list of all campsites | Published / Drafts filter support | Zainab, with Ibrahim | Done |
| **US 03.05.01** Browse profiles | Searchable list of all profiles with role filters | Add reservation/report visibility on profile moderation | Zainab | Done |
| **US 01.11.01** See the app policy | App policy and Camping guidelines screens | Complete as designed | Zainab | Done |

**Also across the app:** error states and loading/retry handling when Firestore requests fail were added across screens in Sprint 4.

The other Part 3 stories (01.01.01 – 01.01.06, 01.02.01, 01.02.02, 02.01.01, 02.01.03, 02.03.01, 02.04.01, 02.04.03 – 02.04.05, 02.04.07, 02.09.01) have no known gaps.

---

## Part 4 stories explained

The 35 Part 4 stories fall into 7 core features plus the bonus Wow Factor features. Together they complete the app's main journey: **an owner opens a lottery → campers join → the app draws winners → winners book → everyone manages their reservations**, plus messaging, QR codes, admin moderation, **CampMatch**, and **Rolling Lottery**.

### 1. The draw and shared lotteries (Skanda): 13 points — Done
- **US 02.05.01 Automatically draw winners** when the registration period ends. The app picks the set number of winners at random from the waitlist and marks every entry `WON` or `LOST`.
- **US 02.04.08** *(new)* **List campsites together with other owners** in one lottery. An owner invites another owner's campsites into their lottery for the same period, and the other owner accepts.

### 2. Multi-campsite lotteries, winning, booking & Wow Factor (Chitkarsh): 15 points + Wow Factor — Done
- **US 02.04.02 List several of my campsites in one lottery** (winner selection and booking flow).
- **US 01.04.01** After winning, see the dates still open in the booking period.
- **US 01.04.02** After winning a multi-campsite lottery, choose which campsite and which dates.
- **US 01.04.03** Decline the win if plans changed or no dates work.
- Booking creates a **`Reservation`**, backed by **`ReservationRepository`** (`FirestoreReservationRepository` / `FakeReservationRepository`).
- **Wow Factor (CampMatch & Rolling Lottery):** Built and integrated by **Chitkarsh** (with **Ibrahim** helping on bug fixes and merge conflicts).

### 3. Notifications (Aarav): 15 points — Done
- **US 01.03.01 / 01.03.02** Campers get a notification when they win or lose a draw.
- **US 01.10.01** Campers can opt out of notifications (`User.notificationsOptOut`).
- **US 02.10.01** Owners send a notification to everyone on their lottery's waitlist.
- **US 02.10.02** Owners see every notification they have sent.

### 4. My reservations (Kasey): 13 points — Done
- **US 01.05.01** Get a confirmation once a reservation is made.
- **US 01.06.01 / 01.06.02** See my active and past reservations (storyboard Scenario 4).
- **US 01.07.01** Cancel a reservation, following the campsite's cancellation policy.
- **US 01.07.02 / 01.05.02** Get the reservation or cancellation as a notification or a downloadable **CSV** file.

### 5. Owner reservations, image upload & Wow Factor fixes (Ibrahim): 14 points — Done
- **US 02.06.01** See booked dates on the campsite's availability calendar (the red days in Figma).
- **US 02.07.01 – 02.07.03** Lists of active, past and cancelled reservations.
- **US 02.08.01** Reject a reservation, which notifies the guest.
- **US 01.08.02** *(new)* **Add, change or remove my profile photo**, sharing the image picker and uploader with campsite photos.
- **Support:** Assisted Chitkarsh with bug fixes, code fixes, and resolving merge conflicts for the Wow Factor features.

### 6. QR codes and messaging (Neaz): 16 points — Done
- **US 02.02.01** Generate a unique QR code for each campsite, shown on the owner's campsite page.
- **US 01.12.01** Scan that QR code to open the campsite's details.
- **US 02.12.01** An owner messages a guest who is reserving their campsite.
- **US 01.14.01** *(new)* A camper messages the owner about a reservation they have.
- **US 03.12.01** The admin's read-only log of all owner-to-camper messages.

### 7. Admin moderation, ratings and reviews (Zainab): 16 points — Done
- **US 03.06.01 / 03.03.01** Browse every uploaded image and remove inappropriate ones.
- **US 03.07.01** Review reports against an owner and remove an owner who breaks the app policy.
- **US 03.08.01** The admin's read-only log of all notifications.
- **US 01.13.02** *(new)* **Post a review for a campsite.**
- **US 03.09.01 / 03.10.01** *(new)* The admin removes ratings and reviews that break the app policy.

---

## Who does what

Everyone continues in their Part 3 area, so each person extends code they already know. Story points are spread evenly (13 to 16 each).

### Part 4 stories

Stories marked *(new)* were added to the backlog for Part 4.

| Member | Area | User story | Description | Points | Risk | Status |
|---|---|---|---|---|---|---|
| **Skanda** | Lottery | US 02.05.01 | Automatically draw winners after the registration period ends | 8 | High | Done |
| | | US 02.04.08 *(new)* | List campsites together with other owners in one lottery | 5 | High | Done |
| | | | **Total** | **13** | | **Done** |
| **Chitkarsh** | Waitlist, Booking & Wow Factor | US 02.04.02 | List multiple campsites in one lottery | 5 | High | Done |
| | | US 01.04.01 | See the dates I can reserve after winning | 3 | High | Done |
| | | US 01.04.02 | Choose campsite and dates after winning a multi-campsite lottery | 5 | High | Done |
| | | US 01.04.03 | Decline the reservation after winning | 2 | Low | Done |
| | | **Wow Factor** | CampMatch recommendation engine & Rolling Lottery auto-refill system | — | — | Done |
| | | | **Total** | **15** | | **Done** |
| **Aarav** | Identity, Profile & Notifications | US 01.03.01 | Receive a notification when I win | 5 | High | Done |
| | | US 01.03.02 | Receive a notification when I lose | 2 | Low | Done |
| | | US 01.10.01 | Opt out of receiving notifications | 1 | Low | Done |
| | | US 02.10.01 | Owner sends notifications to the waitlist | 5 | High | Done |
| | | US 02.10.02 | View all notifications I have sent | 2 | Low | Done |
| | | | **Total** | **15** | | **Done** |
| **Ibrahim** | Campsite Management, Images & Wow Factor Fixes | US 02.06.01 | View the booked dates for my campsite | 3 | Low | Done |
| | | US 02.07.01 | View a list of active reservations | 3 | Low | Done |
| | | US 02.07.02 | View a list of past reservations | 1 | Low | Done |
| | | US 02.07.03 | View a list of cancelled reservations | 1 | Low | Done |
| | | US 02.08.01 | Reject a reservation | 3 | Medium | Done |
| | | US 01.08.02 *(new)* | Add, update or remove my profile image | 3 | Medium | Done |
| | | **Wow Factor Support** | Bug fixes, code fixes, and merge conflict resolution | — | — | Done |
| | | | **Total** | **14** | | **Done** |
| **Neaz** | Discovery, QR & Messaging | US 01.12.01 | Scan a QR code to open campsite details | 3 | High | Done |
| | | US 02.02.01 | Generate a unique QR code for a campsite | 3 | High | Done |
| | | US 02.12.01 | Message a user who is reserving my campsite | 5 | High | Done |
| | | US 01.14.01 *(new)* | Message the owner about a reservation I have | 3 | Medium | Done |
| | | US 03.12.01 | Review logs of all owner-to-entrant messages | 2 | Low | Done |
| | | | **Total** | **16** | | **Done** |
| **Zainab** | Admin, Ratings & Reviews | US 03.06.01 | Browse uploaded images | 3 | Low | Done |
| | | US 03.03.01 | Remove images | 2 | Low | Done |
| | | US 03.07.01 | Remove campsite owners who violate app policy | 3 | Medium | Done |
| | | US 03.08.01 | Review logs of all notifications | 2 | Low | Done |
| | | US 01.13.02 *(new)* | Post a review for a campsite | 2 | Low | Done |
| | | US 03.09.01 *(new)* | Remove campsite ratings that violate app policy | 2 | Low | Done |
| | | US 03.10.01 *(new)* | Remove campsite reviews that violate app policy | 2 | Low | Done |
| | | | **Total** | **16** | | **Done** |
| **Kasey** *(new member)* | My Reservations | US 01.05.01 | Receive confirmation of my reservation | 2 | Low | Done |
| | | US 01.05.02 | Reservation by notification or downloadable CSV | 3 | Low | Done |
| | | US 01.06.01 | View my active reservations | 2 | Low | Done |
| | | US 01.06.02 | View my past reservations | 1 | Low | Done |
| | | US 01.07.01 | Cancel my reservation | 3 | Medium | Done |
| | | US 01.07.02 | Cancellation confirmation by notification or CSV | 2 | Low | Done |
| | | | **Total** | **13** | | **Done** |
| | | | **All members: 35 stories** | **102** | | **Done** |

**Why this split:** each person's stories are related to each other and to the code they built in Part 3, and everyone has 13 to 16 points. Skanda's 13 points include the 8-point draw, the riskiest story left. **Chitkarsh** took on the 15-point booking/multi-site waitlist suite and also led and implemented the **Wow Factor** features (**CampMatch** and **Rolling Lottery**), with **Ibrahim** assisting on bug fixes and merge conflicts. Kasey, who joined for Part 4, has the lowest-risk set.

**Points per member:** Skanda 13 · Chitkarsh 15 (+ Wow Factor) · Aarav 15 · Ibrahim 14 (+ Wow Factor fixes) · Neaz 16 · Zainab 16 · Kasey 13.

### Part 3 gaps to close

| Member | Fixes to Part 3 stories | Status |
|---|---|---|
| **Skanda** | Show the winners on the lottery details page once the draw runs (US 02.04.06) | Done |
| **Chitkarsh** | Ask for the rules agreement again at the booking step (US 02.11.01) | Done |
| **Aarav** | Switch `AppContainer` to `FirestoreUserRepository` and add the Firestore security rule that stops users changing their own roles (US 01.09.01, 01.07.03, 01.08.01); fix "Manage profile" and "App policy" on the Welcome back greeting | Done |