# Product Backlog & Project Board

## Project Part 3 (Half-Way Checkpoint)
This phase establishes the core database foundation, user authentication, profile management, campsite CRUD (Create, Read, Update, Delete) operations, and basic waitlist entry.

| # | US ID | Description | Story Points | Risk Level |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **US 01.01.01** | As an entrant, I want to search for campsites. | 5 | Medium |
| 2 | **US 01.01.02** | As an entrant, I want to filter campsites by location, date, and number of guests. | 5 | Medium |
| 3 | **US 01.01.03** | As an entrant, I want to see a list of campsites based on my filters. | 2 | Low |
| 4 | **US 01.01.04** | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | 1 | Low |
| 5 | **US 01.01.05** | As an entrant, I want to see details of a campsite. | 2 | Low |
| 6 | **US 01.01.06** | As an entrant, I want to join an active lottery from the campsite details screen. | 1 | Low |
| 7 | **US 01.02.01** | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | Medium |
| 8 | **US 01.02.02** | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | Low |
| 9 | **US 01.07.03** | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | 2 | Low |
| 10 | **US 01.08.01** | As an entrant, I want to delete my profile. | 1 | Low |
| 11 | **US 01.09.01** | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | 3 | Low |
| 12 | **US 01.11.01** | As an entrant, I want to see the app policy and guidelines. | 1 | Low |
| 13 | **US 01.13.01** | As an entrant, I want to give a rating for a campsite. | 2 | Low |
| 14 | **US 02.01.01** | As a campsite owner, I want to register my campsite with the app. | 3 | Medium |
| 15 | **US 02.01.02** | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | 3 | Medium |
| 16 | **US 02.01.03** | As a campsite owner, I want to update details about my campsite. | 2 | Low |
| 17 | **US 02.01.04** | As a campsite owner, I want to view details of my campsite. | 1 | Low |
| 18 | **US 02.03.01** | As a campsite owner, I want to view a list of my campsites. | 2 | Low |
| 19 | **US 02.04.01** | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 3 | Medium |
| 20 | **US 02.04.02** | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | 5 | Medium |
| 21 | **US 02.04.03** | As a campsite owner, I want to set a registration period. | 1 | Low |
| 22 | **US 02.04.04** | As a campsite owner, I want to set a booking period. | 1 | Low |
| 23 | **US 02.04.05** | As a campsite owner, I want to set the number of lottery winners. | 1 | Low |
| 24 | **US 02.04.06** | As a campsite owner, I want to update my campsite lottery listing. | 2 | Low |
| 25 | **US 02.04.07** | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | 1 | Low |
| 26 | **US 02.09.01** | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 2 | Low |
| 27 | **US 02.11.01** | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 1 | Low |
| 28 | **US 03.04.01** | As an admin, I want to browse campsites. | 2 | Low |
| 29 | **US 03.05.01** | As an admin, I want to browse profiles. | 2 | Low |
| 30 | **US 03.11.01** | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | 3 | Medium |

---

## Project Part 4 (Final Release)
This phase focuses on the complex technical integrations, including the automated lottery draw algorithm, Firebase Cloud Messaging (notifications), QR code generation/scanning, CSV exports, and administrative moderation tools.

| # | US ID | Description | Story Points | Risk Level |
| :--- | :--- | :--- | :--- | :--- |
| 31 | **US 01.03.01** | As an entrant, I want to receive a notification when I win the campsite lottery. | 5 | Medium |
| 32 | **US 01.03.02** | As an entrant, I want to receive a notification when I lose the campsite lottery. | 5 | Medium |
| 33 | **US 01.04.01** | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | 5 | Medium |
| 34 | **US 01.04.02** | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | 5 | Medium |
| 35 | **US 01.04.03** | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | 3 | Low |
| 36 | **US 01.05.01** | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | Low |
| 37 | **US 01.05.02** | As an entrant, I want to receive reservation by notification or downloadable CSV. | 3 | Low |
| 38 | **US 01.06.01** | As an entrant, I want to view a list of my active reservations. | 2 | Low |
| 39 | **US 01.06.02** | As an entrant, I want to view a list of my past reservations. | 2 | Low |
| 40 | **US 01.07.01** | As an entrant, I want to cancel my campsite reservation. | 2 | Low |
| 41 | **US 01.07.02** | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | 3 | Low |
| 42 | **US 01.10.01** | As an entrant, I want to opt out of receiving notifications. | 2 | Low |
| 43 | **US 01.12.01** | As an entrant, I want to view campsite details by scanning the promotional QR code. | 8 | High |
| 44 | **US 02.02.01** | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 8 | High |
| 45 | **US 02.05.01** | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 13 | High |
| 46 | **US 02.06.01** | As a campsite owner, I want to view the currently booked dates for my campsite. | 3 | Low |
| 47 | **US 02.07.01** | As a campsite owner, I want to view a list of active reservations. | 2 | Low |
| 48 | **US 02.07.02** | As a campsite owner, I want to view a list of past reservations. | 2 | Low |
| 49 | **US 02.07.03** | As a campsite owner, I want to view a list of cancelled reservations. | 2 | Low |
| 50 | **US 02.08.01** | As a campsite owner, I want to reject a reservation. | 2 | Low |
| 51 | **US 02.10.01** | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | 5 | Medium |
| 52 | **US 02.10.02** | As a campsite owner, I want to view a list of all notifications I have sent. | 2 | Low |
| 53 | **US 02.12.01** | As a campsite owner, I want to message a user who is reserving my campsite. | 8 | Medium |
| 54 | **US 03.01.01** | As an admin, I want to remove registered campsites. | 2 | Low |
| 55 | **US 03.02.01** | As an admin, I want to remove profiles. | 2 | Low |
| 56 | **US 03.03.01** | As an admin, I want to remove images. | 2 | Low |
| 57 | **US 03.06.01** | As an admin, I want to browse uploaded images so I can remove them if necessary. | 3 | Low |
| 58 | **US 03.07.01** | As an admin, I want to remove campsite owners that violate app policy. | 2 | Low |
| 59 | **US 03.08.01** | As an admin, I want to review logs of all notifications. | 3 | Low |
| 60 | **US 03.12.01** | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 5 | Low |