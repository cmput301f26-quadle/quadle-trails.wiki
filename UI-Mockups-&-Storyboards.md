# UI Mockups & Storyboards

The mockups and storyboards below show the main screens of Quadle Trails and how a user moves between them. All 60 user stories from the [Product Backlog](Product-Backlog-&-Project-Board) are covered. They are grouped into **8 scenarios**, where a scenario is one goal that a person reaches by completing several user stories. Every phone screen in a storyboard is labelled with the user story (US) number it supports.

**Terminology:** the user stories say **entrant**, but the app screens say **Camper**. They mean the same person. Likewise, **campsite owner** appears as **Owner** (the **Hosting** screen) and **waiting list** appears as **lottery pool**. See [CRC Cards](CRC-Cards#terminology) for the full list.

**Contents**
- [UI Mockups](#ui-mockups)
- [How to read the storyboards](#how-to-read-the-storyboards)
- [Scenario overview](#scenario-overview)
- [Scenario 1: A user gets started](#scenario-1-a-user-gets-started)
- [Scenario 2: A camper finds a campsite](#scenario-2-a-camper-finds-a-campsite)
- [Scenario 3: A camper enters a lottery](#scenario-3-a-camper-enters-a-lottery)
- [Scenario 4: A camper books and manages a stay](#scenario-4-a-camper-books-and-manages-a-stay)
- [Scenario 5: An owner manages campsites](#scenario-5-an-owner-manages-campsites)
- [Scenario 6: An owner runs a lottery](#scenario-6-an-owner-runs-a-lottery)
- [Scenario 7: An owner manages reservations](#scenario-7-an-owner-manages-reservations)
- [Scenario 8: An admin keeps Quadle safe](#scenario-8-an-admin-keeps-quadle-safe)
- [User story to screen index](#user-story-to-screen-index)

---

## UI Mockups

The board below shows the most important screens and dialogs of the app, grouped by role: **camper (entrant)**, **campsite owner**, and **admin**. Each mockup has:

- **User story number** (green) for the requirement it supports
- **Title and description** explaining the key elements on the screen and what they do

Major dialogs are included, such as the **Remove campsite** confirmation and the rules agreement before booking. Every other screen appears inside the storyboards below, so all 60 user stories are covered. Click the board to open it at full resolution.

![Combined UI mockups: 7 camper screens, 7 campsite owner screens and 7 admin screens, each labelled with its user story and a note on its key elements](images/mockups/combined-ui-mockups.png)

| Role | Screens shown |
| :--- | :--- |
| Camper (entrant) | Welcome (US 01.09.01), Filters (US 01.01.02), Campsite details (US 01.01.05, 01.01.06), Lottery results (US 01.03.01, 01.03.02), Pick dates or decline (US 01.04.01, 01.04.03), Read the rules (US 02.11.01), My reservations (US 01.06.01, 01.07.01) |
| Campsite owner | My campsites (US 02.03.01), Register campsite (US 02.01.01, 02.01.02), Campsite details with QR code (US 02.01.04, 02.02.01), Lottery review (US 02.04.01 – 02.04.07), Waitlist (US 02.09.01, 02.10.01), Winners drawn (US 02.05.01), Reservation (US 02.12.01, 02.08.01) |
| Admin | Admin home, Choose a mode (US 03.11.01), Browse campsites (US 03.04.01), Remove campsite (US 03.01.01), Uploaded images (US 03.06.01, 03.03.01), Policy review (US 03.07.01), Notification logs (US 03.08.01) |

---

## How to read the storyboards

- Follow the arrows. The numbered steps in each scenario run from top to bottom.
- The label above each phone shows its user story number and screen name.
- The text on an arrow is the action that moves the user to the next screen.
- A grey box at the end of an arrow means the flow continues in another scenario.
- Click any storyboard to open it at full resolution and zoom in.

| Arrow | Meaning |
| :--- | :--- |
| 🟩 Green, solid | Tap (the main path) |
| 🟧 Orange, solid | Alternative path (e.g. returning device, no results, empty list) |
| 🟥 Red, solid | Cancel, decline, or remove |
| ⬜ Grey, dashed | Automatic (done by the app, not the user) |

## Scenario overview

![Overview of the 8 scenarios and the arrow legend](images/storyboards/00-guide.png)

| # | Scenario | Actor | Summary |
| :---: | :--- | :--- | :--- |
| 1 | [A user gets started](#scenario-1-a-user-gets-started) | Everyone | Opens the app with no login, manages their profile and settings, or deletes the account. |
| 2 | [A camper finds a campsite](#scenario-2-a-camper-finds-a-campsite) | Entrant | Searches, filters, previews results and opens a campsite, or scans its QR poster. |
| 3 | [A camper enters a lottery](#scenario-3-a-camper-enters-a-lottery) | Entrant | Joins or leaves the waiting list, then finds out if they won. |
| 4 | [A camper books and manages a stay](#scenario-4-a-camper-books-and-manages-a-stay) | Entrant | Picks a campsite and dates, accepts the rules, gets a confirmation, can cancel, and rates the stay. |
| 5 | [An owner manages campsites](#scenario-5-an-owner-manages-campsites) | Campsite owner | Adds a campsite, views and edits it, and shares its unique QR code. |
| 6 | [An owner runs a lottery](#scenario-6-an-owner-runs-a-lottery) | Campsite owner | Sets campsites, dates, winners and an optional cap, edits before the draw, updates the waiting list; the app draws winners. |
| 7 | [An owner manages reservations](#scenario-7-an-owner-manages-reservations) | Campsite owner | Sees booked dates and active, past and cancelled bookings; messages a guest or rejects a booking. |
| 8 | [An admin keeps Quadle safe](#scenario-8-an-admin-keeps-quadle-safe) | Admin | Switches roles, removes campsites, images, profiles and rule-breaking owners, and reviews logs. |

---

## Scenario 1: A user gets started

**Actor:** Everyone. The app identifies the user by their device, so there is no sign-up or login. From here a user can edit their profile, change settings, read the app policy, or delete their profile.

![Scenario 1 storyboard: A user gets started](images/storyboards/01-a-user-gets-started.png)

---

## Scenario 2: A camper finds a campsite

**Actor:** Entrant. A camper searches and filters campsites, previews a result and opens its details. They can also open a campsite directly by scanning its promotional QR code. From the details screen they can join the lottery ([Scenario 3](#scenario-3-a-camper-enters-a-lottery)).

![Scenario 2 storyboard: A camper finds a campsite](images/storyboards/02-a-camper-finds-a-campsite.png)

---

## Scenario 3: A camper enters a lottery

**Actor:** Entrant. A camper joins a campsite's waiting list from the details screen and can leave it before the draw. When registration closes, the app draws the winners and notifies everyone who entered.

![Scenario 3 storyboard: A camper enters a lottery](images/storyboards/03-a-camper-enters-a-lottery.png)

---

## Scenario 4: A camper books and manages a stay

**Actor:** Entrant. A lottery winner picks a campsite (if the lottery covered several) and dates, reads and accepts the campsite rules, and receives a confirmation. Later they can view their active and past reservations, cancel a booking, or rate the campsite after their stay.

![Scenario 4 storyboard: A camper books and manages a stay](images/storyboards/04-a-camper-books-and-manages-a-stay.png)

---

## Scenario 5: An owner manages campsites

**Actor:** Campsite owner. An owner registers a new campsite with its details, then views, edits and shares it. Each campsite gets a unique QR code that campers can scan ([Scenario 2](#scenario-2-a-camper-finds-a-campsite)).

![Scenario 5 storyboard: An owner manages campsites](images/storyboards/05-an-owner-manages-campsites.png)

---

## Scenario 6: An owner runs a lottery

**Actor:** Campsite owner. An owner creates a lottery for one or more campsites, sets the registration and booking periods, the number of winners and an optional waitlist cap, then publishes it. They can edit the lottery before the draw and notify the people on the waiting list. When registration closes, the app automatically draws the winners.

![Scenario 6 storyboard: An owner runs a lottery](images/storyboards/06-an-owner-runs-a-lottery.png)

---

## Scenario 7: An owner manages reservations

**Actor:** Campsite owner. An owner checks which dates are booked and browses active, past and cancelled reservations. From a reservation they can message the guest or reject the booking.

![Scenario 7 storyboard: An owner manages reservations](images/storyboards/07-an-owner-manages-reservations.png)

---

## Scenario 8: An admin keeps Quadle safe

**Actor:** Admin. An admin can switch to the owner or entrant role with the same profile. In admin mode they browse and remove campsites, images and profiles, remove owners who break the app policy, and review the logs of notifications and messages.

![Scenario 8 storyboard: An admin keeps Quadle safe](images/storyboards/08-an-admin-keeps-quadle-safe.png)

---

## User story to screen index

Every user story in the backlog and the screens that cover it.

| User story | Description | Screens |
| :--- | :--- | :--- |
| US 01.01.01 | As an entrant, I want to search for campsites. | [Scenario 1](#scenario-1-a-user-gets-started): Explore<br>[Scenario 2](#scenario-2-a-camper-finds-a-campsite): Search |
| US 01.01.02 | As an entrant, I want to filter campsites by location, date, and number of guests. | [Scenario 2](#scenario-2-a-camper-finds-a-campsite): Filters |
| US 01.01.03 | As an entrant, I want to see a list of campsites based on my filters. | [Scenario 2](#scenario-2-a-camper-finds-a-campsite): Filtered list, No matches |
| US 01.01.04 | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | [Scenario 2](#scenario-2-a-camper-finds-a-campsite): Summary |
| US 01.01.05 | As an entrant, I want to see details of a campsite. | [Scenario 2](#scenario-2-a-camper-finds-a-campsite): Campsite details |
| US 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | [Scenario 3](#scenario-3-a-camper-enters-a-lottery): Join from details, Already joined |
| US 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | [Scenario 3](#scenario-3-a-camper-enters-a-lottery): On the waiting list |
| US 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | [Scenario 3](#scenario-3-a-camper-enters-a-lottery): Left the list |
| US 01.03.01 | As an entrant, I want to receive a notification when I win the campsite lottery. | [Scenario 3](#scenario-3-a-camper-enters-a-lottery): You won |
| US 01.03.02 | As an entrant, I want to receive a notification when I lose the campsite lottery. | [Scenario 3](#scenario-3-a-camper-enters-a-lottery): Not picked |
| US 01.04.01 | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Pick dates |
| US 01.04.02 | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Pick a campsite |
| US 01.04.03 | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Declined |
| US 01.05.01 | As an entrant, I want to receive confirmation of my campsite reservation. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Confirmed |
| US 01.05.02 | As an entrant, I want to receive reservation by notification or downloadable CSV. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Notification + CSV |
| US 01.06.01 | As an entrant, I want to view a list of my active reservations. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Active |
| US 01.06.02 | As an entrant, I want to view a list of my past reservations. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Past |
| US 01.07.01 | As an entrant, I want to cancel my campsite reservation. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Cancel? |
| US 01.07.02 | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Cancelled + CSV |
| US 01.07.03 | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | [Scenario 1](#scenario-1-a-user-gets-started): Edit profile |
| US 01.08.01 | As an entrant, I want to delete my profile. | [Scenario 1](#scenario-1-a-user-gets-started): Delete profile?, Profile deleted |
| US 01.09.01 | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | [Scenario 1](#scenario-1-a-user-gets-started): Welcome, Welcome back, Device profile |
| US 01.10.01 | As an entrant, I want to opt out of receiving notifications. | [Scenario 1](#scenario-1-a-user-gets-started): Notifications off |
| US 01.11.01 | As an entrant, I want to see the app policy and guidelines. | [Scenario 1](#scenario-1-a-user-gets-started): App policy, Guidelines |
| US 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | [Scenario 2](#scenario-2-a-camper-finds-a-campsite): Scanner, Campsite from QR, Invalid QR |
| US 01.13.01 | As an entrant, I want to give a rating for a campsite. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Rate, Rating sent |
| US 02.01.01 | As a campsite owner, I want to register my campsite with the app. | [Scenario 5](#scenario-5-an-owner-manages-campsites): Register campsite, Published |
| US 02.01.02 | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | [Scenario 5](#scenario-5-an-owner-manages-campsites): Register campsite |
| US 02.01.03 | As a campsite owner, I want to update details about my campsite. | [Scenario 5](#scenario-5-an-owner-manages-campsites): Edit campsite |
| US 02.01.04 | As a campsite owner, I want to view details of my campsite. | [Scenario 5](#scenario-5-an-owner-manages-campsites): Campsite details |
| US 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | [Scenario 5](#scenario-5-an-owner-manages-campsites): Unique QR, Share QR |
| US 02.03.01 | As a campsite owner, I want to view a list of my campsites. | [Scenario 5](#scenario-5-an-owner-manages-campsites): My campsites |
| US 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Create a lottery, Review, Published |
| US 02.04.02 | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Several campsites |
| US 02.04.03 | As a campsite owner, I want to set a registration period. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Registration period |
| US 02.04.04 | As a campsite owner, I want to set a booking period. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Booking period, Inline error |
| US 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Winners |
| US 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Lottery details, Edit lottery, Saved, Couldn’t save |
| US 02.04.07 | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Waitlist cap |
| US 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Draw scheduled, Winners drawn, No entrants |
| US 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Booked dates |
| US 02.07.01 | As a campsite owner, I want to view a list of active reservations. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Active |
| US 02.07.02 | As a campsite owner, I want to view a list of past reservations. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Past |
| US 02.07.03 | As a campsite owner, I want to view a list of cancelled reservations. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Cancelled |
| US 02.08.01 | As a campsite owner, I want to reject a reservation. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Reject?, Rejected |
| US 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Choose a lottery, Waitlist, Empty waitlist |
| US 02.10.01 | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Compose, Sent |
| US 02.10.02 | As a campsite owner, I want to view a list of all notifications I have sent. | [Scenario 6](#scenario-6-an-owner-runs-a-lottery): Sent notifications, Details |
| US 02.11.01 | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | [Scenario 4](#scenario-4-a-camper-books-and-manages-a-stay): Read the rules, Rules accepted |
| US 02.12.01 | As a campsite owner, I want to message a user who is reserving my campsite. | [Scenario 7](#scenario-7-an-owner-manages-reservations): Reservation, Compose, Sent |
| US 03.01.01 | As an admin, I want to remove registered campsites. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Remove campsite? |
| US 03.02.01 | As an admin, I want to remove profiles. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Remove profile? |
| US 03.03.01 | As an admin, I want to remove images. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Remove image? |
| US 03.04.01 | As an admin, I want to browse campsites. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Campsites |
| US 03.05.01 | As an admin, I want to browse profiles. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Profiles |
| US 03.06.01 | As an admin, I want to browse uploaded images so I can remove them if necessary. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Images |
| US 03.07.01 | As an admin, I want to remove campsite owners that violate app policy. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Policy review |
| US 03.08.01 | As an admin, I want to review logs of all notifications. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Notification logs |
| US 03.11.01 | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Admin home, Choose a mode |
| US 03.12.01 | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | [Scenario 8](#scenario-8-an-admin-keeps-quadle-safe): Message logs |
