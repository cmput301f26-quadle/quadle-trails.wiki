# Part 4 Plan

This page is our plan for the final release (Project Part 4). It covers:

1. [Where we are](#where-we-are): what is done and what is left
2. [Part 3 stories with unfinished parts](#part-3-stories-with-unfinished-parts): stories marked Done that still have gaps to close
3. [Part 4 stories explained](#part-4-stories-explained): what each remaining feature is and what it depends on
4. [Who does what](#who-does-what): every story and fix, with its owner
5. [Order of work](#order-of-work) and [Sprints](#sprints)
6. [Team-wide tasks](#team-wide-tasks), [Definition of done](#definition-of-done) and [Risks](#risks)

Everything here is based on the [Product Backlog](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Product-Backlog-&-Project-Board) and on the code on `main` as of Nov 20, 2026, including the "Outstanding issues" written at the top of every file.

**Welcome to our new team member, Kasey!** Her part of the plan is under [Tina: getting started](#tina-getting-started).

---

## Where we are

| | Stories | Points |
|---|---|---|
| Done in Part 3 (merged on `main`, with tests) | 31 | 74 |
| Left for Part 4 from the original backlog | 29 | 85 |
| **New stories added for Part 4** | **6** | **17** |
| **Total left for Part 4** | **35** | **102** |
| Total | 66 | 176 |

Two of the remaining stories are already started:
- **US 02.04.02** (several campsites in one lottery): the New lottery wizard already lets an owner tick more than one campsite. The draw and the winner's choice between those campsites are still missing.
- **US 02.02.01** (QR code): the owner's campsite page has a placeholder card where the QR code will go.

Some building blocks exist but aren't used yet:
- The **`Reservation`** model exists, but there is no repository (fake or Firestore) to save or load reservations.
- The **`User.notificationsOptOut`** field exists, but nothing reads or changes it.
- **`FirestoreUserRepository`** exists, but the app still uses the fake user repository.

### New user stories for Part 4

Six stories were added to the backlog. Their points are first estimates, made by comparing them with similar stories; we confirm them at the next meeting.

| # | Story | Points | Risk |
|---|---|---|---|
| 61 | US 01.08.02 As an entrant, I want to add, update, or remove my profile image | 3 | Medium |
| 62 | US 01.13.02 As an entrant, I want to post a review for a campsite | 2 | Low |
| 63 | US 01.14.01 As an entrant, I want to message the campsite owner for a reservation that I have | 3 | Medium |
| 64 | US 02.04.08 As a campsite owner, I want to list multiple campsites with other campsite owners in a lottery for a certain period | 5 | High |
| 65 | US 03.09.01 As an admin, I want to remove campsite ratings that violate app policy | 2 | Low |
| 66 | US 03.10.01 As an admin, I want to remove campsite reviews that violate app policy | 2 | Low |

---

## Part 3 stories with unfinished parts

These stories are marked **Done**: their main flow works, is tested and is merged. But each one has parts that are missing, mostly because they need features we only build in Part 4. We close these gaps in Part 4 so the final app is complete.

| Story | What works now | What is still missing | Owner |
|---|---|---|---|
| **US 01.09.01** Be identified by my device | The app recognizes the device and shows Welcome / Welcome back | Profiles are kept in the **fake** user repository, so they aren't saved in Firestore and are lost on restart. From the Welcome back greeting, "Manage profile" and "App policy" open Home instead of those screens. | Aarav |
| **US 01.07.03** Update my personal information | Name, email and phone can be edited | Changes aren't saved in Firestore (fake repository). "Change photo" is disabled because Firebase Storage isn't enabled; this becomes the new US 01.08.02. | Aarav (photo: Ibrahim, US 01.08.02) |
| **US 01.08.01** Delete my profile | The profile is deleted, with its waitlist entries | Not saved in Firestore (fake repository). Reservations aren't removed, because they don't exist yet. | Aarav |
| **US 03.11.01** Switch between admin, owner and camper | Mode pill and Choose a mode screen work | The mode pill isn't on the Admin home screen. The bottom bar doesn't highlight Settings on Device profile and Choose a mode. | Zainab (both screens are hers) |
| **US 02.01.02** Provide campsite details | All details, tags, map pin and availability can be entered | **Photo upload fails**: it needs Firebase Storage, which needs the Blaze plan. Saving without a photo works. | Ibrahim |
| **US 02.01.04** View details of my campsite | The owner's campsite page shows all details and the availability calendar | Booked days aren't shown on the calendar (needs reservations, US 02.06.01). The "Published" chip is always shown. The QR code card is a placeholder (US 02.02.01). | Ibrahim (QR: Neaz) |
| **US 02.04.06** Update my lottery listing | Edit, delete and the lottery details page work | After the draw, the details page can't list the winners (needs US 02.05.01). | Skanda |
| **US 02.11.01** Confirm the campsite rules | Entrants must agree to the rules before **joining the waitlist** | The story says before **confirming a reservation**. The booking step doesn't exist yet, so the rules check also needs to be added there. | Chitkarsh |
| **US 01.13.01** Rate a campsite | Stars, optional review, edit your rating, live average | Ratings are kept in the **fake** repository, so they're lost on restart. Anyone except the owner can rate; it should be limited to people who stayed there (needs past reservations). Other people's reviews aren't listed; this becomes the new US 01.13.02. | Zainab |
| **US 03.01.01** Remove campsites | Removes the campsite, its lotteries and waitlist entries | Guests with reservations aren't notified and their reservations aren't cancelled (needs reservations and notifications). The campsite's ratings stay in storage. | Zainab |
| **US 03.02.01** Remove profiles | Removes the user, their waitlist entries and their campsites | Their reservations aren't cancelled and affected guests aren't notified. The user's ratings stay in storage. | Zainab |
| **US 03.04.01** Browse campsites | Searchable list of all campsites | No Published / Drafts filter (the campsite model has no published flag). | Zainab, with Ibrahim (model) |
| **US 03.05.01** Browse profiles | Searchable list of all profiles with role filters | No reservation or report counts on each profile (needs reservations and reports). | Zainab |
| **US 01.11.01** See the app policy | App policy and Camping guidelines screens | Nothing missing for the story. The text is fixed in the app rather than loaded from Firestore, which is fine. | Zainab |

**Also across the app:** many screens don't show an error message when Firestore can't be reached; they just show empty data. Each owner adds a simple error state to their own screens in Sprint 4.

The other Part 3 stories (01.01.01 – 01.01.06, 01.02.01, 01.02.02, 02.01.01, 02.01.03, 02.03.01, 02.04.01, 02.04.03 – 02.04.05, 02.04.07, 02.09.01) have no known gaps.

---

## Part 4 stories explained

The 35 remaining stories fall into 7 features. Together they complete the app's main journey: **an owner opens a lottery → campers join → the app draws winners → winners book → everyone manages their reservations**, plus messaging, QR codes and admin moderation.

### 1. The draw and shared lotteries (Skanda): 13 points
- **US 02.05.01 Automatically draw winners** when the registration period ends. The app picks the set number of winners at random from the waitlist and marks every entry `WON` or `LOST`. **This is the most important story left**: notifications, booking and reservations all start from it.
- **US 02.04.08** *(new)* **List campsites together with other owners** in one lottery. An owner invites another owner's campsites into their lottery for the same period, and the other owner accepts. This builds on Skanda's lottery wizard.

### 2. Multi-campsite lotteries, winning and booking (Chitkarsh): 15 points
- **US 02.04.02 List several of my campsites in one lottery.** The wizard already lets an owner tick several campsites. What's left is making the winner's side work with them, so it sits with US 01.04.02.
- **US 01.04.01** After winning, see the dates still open in the booking period.
- **US 01.04.02** After winning a multi-campsite lottery, choose which campsite and which dates.
- **US 01.04.03** Decline the win if plans changed or no dates work.
- Booking creates a **`Reservation`**, so Chitkarsh also builds the **`ReservationRepository`** that Tina, Ibrahim, Neaz and Zainab use.

### 3. Notifications (Aarav): 15 points
- **US 01.03.01 / 01.03.02** Campers get a notification when they win or lose a draw.
- **US 01.10.01** Campers can opt out of notifications (the field already exists on `User`).
- **US 02.10.01** Owners send a notification to everyone on their lottery's waitlist.
- **US 02.10.02** Owners see every notification they have sent.
- Aarav builds the **`Notification`** model and **`NotificationRepository`**, and fills the **Notifications tab** (which shows an empty state today).

### 4. My reservations (Kasey): 13 points
- **US 01.05.01** Get a confirmation once a reservation is made.
- **US 01.06.01 / 01.06.02** See my active and past reservations (storyboard Scenario 4).
- **US 01.07.01** Cancel a reservation, following the campsite's cancellation policy.
- **US 01.07.02 / 01.05.02** Get the reservation or cancellation as a notification or a downloadable **CSV** file.

### 5. Owner reservations and image upload (Ibrahim): 14 points
- **US 02.06.01** See booked dates on the campsite's availability calendar (the red days in Figma).
- **US 02.07.01 – 02.07.03** Lists of active, past and cancelled reservations.
- **US 02.08.01** Reject a reservation, which notifies the guest.
- **US 01.08.02** *(new)* **Add, change or remove my profile photo.** Ibrahim already owns photo upload (Firebase Storage) for campsites, so he builds one shared image picker and uploader and uses it for profile photos too. He agrees with Aarav where the button goes on Edit profile, since that screen is Aarav's.

### 6. QR codes and messaging (Neaz): 16 points
- **US 02.02.01** Generate a unique QR code for each campsite, shown on the owner's campsite page.
- **US 01.12.01** Scan that QR code to open the campsite's details.
- **US 02.12.01** An owner messages a guest who is reserving their campsite.
- **US 01.14.01** *(new)* A camper messages the owner about a reservation they have. Same conversation as US 02.12.01, from the camper's side.
- **US 03.12.01** The admin's read-only log of all owner-to-camper messages, built on Neaz's own message data.
- Neaz builds the **`Message`** model and repository, and fills the **Messages tab**.

### 7. Admin moderation, ratings and reviews (Zainab): 16 points
- **US 03.06.01 / 03.03.01** Browse every uploaded image and remove inappropriate ones.
- **US 03.07.01** Review reports against an owner and remove an owner who breaks the app policy (Policy review screen in Scenario 8). Zainab builds the **`Report`** model.
- **US 03.08.01** The admin's read-only log of all notifications.
- **US 01.13.02** *(new)* **Post a review for a campsite.** The rating sheet already has an optional review; this story adds a list of everyone's reviews on the campsite page and lets campers post or edit theirs.
- **US 03.09.01 / 03.10.01** *(new)* The admin removes ratings and reviews that break the app policy. Removing a rating updates the campsite's average.

---

## Who does what

Everyone continues in their Part 3 area, so each person extends code they already know. Story points are spread evenly (13 to 16 each).

### Part 4 stories

Stories marked *(new)* were added to the backlog for Part 4.

| Member | Area | User story | Description | Points | Risk |
|---|---|---|---|---|---|
| **Skanda** | Lottery | US 02.05.01 | Automatically draw winners after the registration period ends | 8 | High |
| | | US 02.04.08 *(new)* | List campsites together with other owners in one lottery | 5 | High |
| | | | **Total** | **13** | |
| **Chitkarsh** | Waitlist & Booking | US 02.04.02 | List multiple campsites in one lottery | 5 | High |
| | | US 01.04.01 | See the dates I can reserve after winning | 3 | High |
| | | US 01.04.02 | Choose campsite and dates after winning a multi-campsite lottery | 5 | High |
| | | US 01.04.03 | Decline the reservation after winning | 2 | Low |
| | | | **Total** | **15** | |
| **Aarav** | Identity, Profile & Notifications | US 01.03.01 | Receive a notification when I win | 5 | High |
| | | US 01.03.02 | Receive a notification when I lose | 2 | Low |
| | | US 01.10.01 | Opt out of receiving notifications | 1 | Low |
| | | US 02.10.01 | Owner sends notifications to the waitlist | 5 | High |
| | | US 02.10.02 | View all notifications I have sent | 2 | Low |
| | | | **Total** | **15** | |
| **Ibrahim** | Campsite Management & Images | US 02.06.01 | View the booked dates for my campsite | 3 | Low |
| | | US 02.07.01 | View a list of active reservations | 3 | Low |
| | | US 02.07.02 | View a list of past reservations | 1 | Low |
| | | US 02.07.03 | View a list of cancelled reservations | 1 | Low |
| | | US 02.08.01 | Reject a reservation | 3 | Medium |
| | | US 01.08.02 *(new)* | Add, update or remove my profile image | 3 | Medium |
| | | | **Total** | **14** | |
| **Neaz** | Discovery, QR & Messaging | US 01.12.01 | Scan a QR code to open campsite details | 3 | High |
| | | US 02.02.01 | Generate a unique QR code for a campsite | 3 | High |
| | | US 02.12.01 | Message a user who is reserving my campsite | 5 | High |
| | | US 01.14.01 *(new)* | Message the owner about a reservation I have | 3 | Medium |
| | | US 03.12.01 | Review logs of all owner-to-entrant messages | 2 | Low |
| | | | **Total** | **16** | |
| **Zainab** | Admin, Ratings & Reviews | US 03.06.01 | Browse uploaded images | 3 | Low |
| | | US 03.03.01 | Remove images | 2 | Low |
| | | US 03.07.01 | Remove campsite owners who violate app policy | 3 | Medium |
| | | US 03.08.01 | Review logs of all notifications | 2 | Low |
| | | US 01.13.02 *(new)* | Post a review for a campsite | 2 | Low |
| | | US 03.09.01 *(new)* | Remove campsite ratings that violate app policy | 2 | Low |
| | | US 03.10.01 *(new)* | Remove campsite reviews that violate app policy | 2 | Low |
| | | | **Total** | **16** | |
| **Kasey* *(new member)* | My Reservations | US 01.05.01 | Receive confirmation of my reservation | 2 | Low |
| | | US 01.05.02 | Reservation by notification or downloadable CSV | 3 | Low |
| | | US 01.06.01 | View my active reservations | 2 | Low |
| | | US 01.06.02 | View my past reservations | 1 | Low |
| | | US 01.07.01 | Cancel my reservation | 3 | Medium |
| | | US 01.07.02 | Cancellation confirmation by notification or CSV | 2 | Low |
| | | | **Total** | **13** | |
| | | | **All members: 35 stories** | **102** | |

**Why this split:** each person's stories are related to each other and to the code they built in Part 3, and everyone has 13 to 16 points. Skanda's 13 points include the 8-point draw, the riskiest story left, and he also leads the wow factor. Kasey, who is new, has the lowest-risk set.

**Points per member:** Skanda 13 · Chitkarsh 15 · Aarav 15 · Ibrahim 14 · Neaz 16 · Zainab 16 · Kasey 13.

### Part 3 gaps to close

| Member | Fixes to Part 3 stories |
|---|---|
| **Skanda** | Show the winners on the lottery details page once the draw runs (US 02.04.06) |
| **Chitkarsh** | Ask for the rules agreement again at the booking step (US 02.11.01) |
| **Aarav** | Switch `AppContainer` to `FirestoreUserRepository` and add the Firestore security rule that stops users changing their own roles (US 01.09.01, 01.07.03, 01.08.01); fix "Manage profile" and "App policy" on the Welcome back greeting; remove