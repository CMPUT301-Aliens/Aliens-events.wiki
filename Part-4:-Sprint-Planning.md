## How we split the work

We kept the same 3 teams as Part 3: User, Owner, and Admin. Each team's stories have a matching label on GitHub. 
we added 6 new stories (#108 to #113)
| Team | Members | Stories for the final checkpoint |
|---|---|---|
| User team (entrants) | Edward, Mudit, Owen Ayotte | Winning and booking (#30, #31, #52), cancellation confirmation (#58), and match score ranking (bonus). App policy (#19), profile image (#108), QR scan (#25), active and past reservations (#55, #56), and cancelling a reservation (#57). Joining and leaving the waitlist (#28, #29), and win and lose notifications (#59, #60) |
| Owner team (campsite owners) | Harnoor, Janapriya | QR codes (#13), rules confirmation (#42), booked dates (#36), active, past, and cancelled reservations (#37, #38, #39), rejecting a reservation (#40), and sent notifications (#44). Several campsites in one lottery (#16), booking period (#18), editing a lottery (#33), waitlist capacity (#34), shared lotteries with other owners (#111), and notifying the waitlist (#43) |
| Admin team (administrators) | Esther, Owen Luo | Message logs (#51), messaging between entrants and owners (#110, #45), joining a lottery from the details screen (#27), and reservation confirmation (#53). Removing ratings and reviews (#112, #113), admin as owner or entrant (#50), rating and reviewing campsites (#26, #109), and reservation by notification or CSV (#54) |

Each row shows what one team member planned at the start of the sprint, and how it went.

## Sprint 3 (Nov 23 – Nov 29)

| Who | User stories planned | Update |
|---|---|---|
| Harnoor | US 02.02.01 (#13), US 02.11.01 (#42), US 02.06.01 (#36), US 02.07.01 (#37), US 02.07.02 (#38), US 02.07.03 (#39), US 02.08.01 (#40), US 02.10.02 (#44) | All 8 done: owner reservations screen with a calendar of booked dates, Active, Past, and Cancelled tabs, and reject with refund. Also a QR code that can be downloaded and shared, rules confirmation before reserving, a sent notifications list, and tests (PR #140). Also added images and available dates to the campsite form |
| Janapriya | US 02.04.02 (#16), US 02.04.04 (#18), US 02.04.06 (#33), US 02.04.07 (#34), US 02.04.08 (#111), US 02.10.01 (#43) | All 6 done: notifying waitlist entrants, several campsites in one lottery, editing a lottery until registration ends, optional waitlist capacity, booking period check for winners, pooled lotteries with other owners' campsites, and tests (PRs #116, #119, #121, #124, #125, #131, #141). Also fixed a crash when opening the Owner and Admin screens (PR #122) |
| Esther | US 03.12.01 (#51), US 01.14.01 (#110), US 02.12.01 (#45), US 01.01.06 (#27), US 01.05.01 (#53) | All 5 done: message logs for admins, messaging between entrants and owners, joining and leaving a lottery, the reservation model, database, controller, and confirmation popup, and tests (PRs #114, #115, #123). Also built the welcome screen (PR #134) |
| Owen Luo | US 03.09.01 (#112), US 03.10.01 (#113), US 03.11.01 (#50), US 01.13.01 (#26), US 01.13.02 (#109), US 01.05.02 (#54) | 5 done: rating and reviewing campsites, removing ratings and reviews as an admin, the booking popup with CSV export, and tests (PRs #117, #133, #142). The admin menu for switching roles (#50) is in review (PR #145) |
| Edward | US 01.04.01 (#30), US 01.04.02 (#31), US 01.04.03 (#52), US 01.07.02 (#58), Match Score ranking (bonus) | 4 done: win screen with available dates, choosing a campsite and dates, declining, and match score ranking (PR #132). Connecting the win screen to the booking period check and reservation confirmation is in review (PR #143). Cancellation confirmation (#58) is still to do |
| Mudit | US 01.11.01 (#19), US 01.08.02 (#108), US 01.12.01 (#25), US 01.06.01 (#55), US 01.06.02 (#56), US 01.07.01 (#57) | App policy written (PR #135) and added to the policy page (PR #142). Profile image, QR scan, and active and past reservations are in review (PRs #136, #137, #138, #139). Cancelling a reservation (#57) is still to do |
| Owen Ayotte | US 01.02.01 (#28), US 01.02.02 (#29), US 01.03.01 (#59), US 01.03.02 (#60) | Joining and leaving the waitlist from the campsite screen done, with tests (PRs #118, #127). The active waitlists screen and win and lose notifications (#59, #60) are in progress on his branch |


## Team tasks for the final checkpoint

Besides our user stories, we split up these team tasks. At our Nov 26 meeting we also agreed that anyone who finished their stories early would help with screen navigation and menus.

| Task | Who | Update |
|---|---|---|
| Welcome screen with device ID sign-in, and a placeholder policy screen | Esther | Done: welcome screen that signs in with the device ID, buttons for the 3 roles, a policy screen, and tests (PR #134) |
| Admin menu with the role switcher (US 03.11.01), and connecting the welcome screen to the 3 dashboards | Owen Luo | Done: admin menu for switching between admin, owner, and entrant, with tests (PR #145) |
| Entrant slide-out menu (Explore, Waitlists, Bookings, Profile) on the 4 main entrant screens | Harnoor | Done as part of the UI restyle (PR #149) |
| Orange theme on all screens | Edward | Done: orange app theme (PR #145), and every screen restyled to match the storyboard (PR #149) |
| Mockups and storyboards for the 6 new stories (US 01.14.01, US 02.04.08, US 03.09.01, US 03.10.01, US 01.13.02, US 01.08.02) | Janapriya, Edward | Done(updated them for new stories) |
| Part 4 sprint planning and wiki | Janapriya, Harnoor | Done: this Sprint Planning page |
| Update the UML diagrams | Owen Luo, Esther | Done |
## Sprint 4 (Nov 30 – final checkpoint)

| Who | Planned | Update |
|---|---|---|
| Harnoor | Entrant slide-out menu, sprint planning and wiki | Done: no-bookings message on the calendar (#36) and recipients and details in sent notifications (#44) (PR #152), and citations in her screens (PR #157). The menu was done as part of the UI restyle (PR #149). Helped write this page |
| Janapriya | Sprint planning and wiki, mockups for the 6 new stories | Done: wrote this Sprint Planning page, updated the mockups and storyboard page with Edward, and reviewed and tested teammates' PRs before merging (PRs #136 to #139, #145, #146, #152, #161) |
| Esther | UML diagrams | Done: fixed bugs in Owen Ayotte's waitlist screens (PR #155), set up the Part 4 wiki pages, and added the User UML diagram (PR #160) |
| Owen Luo | Admin menu (#50), UML diagrams | Done: admin menu for switching roles, with tests (PR #145), and the Admin and Owner UML diagrams (PR #158) |
| Edward | Win screen connection (PR #143), cancellation confirmation (#58), orange theme | Done: win screen connected to the booking period check and reservation confirmation (PR #143), cancellation confirmation with CSV (#58) and every screen restyled to match the storyboard (PR #149), a fix in ReservationController (PR #153), and UI tests updated for the new look (PR #159) |
| Mudit | Profile image, QR scan, active and past reservations, cancelling a reservation (#57) | Done: profile image (PR #136), QR scan (PR #137), active and past reservations (PRs #138, #139), cancelling a reservation (PRs #146, #147), and UI tests for the policy screen (PR #161). Removing a profile image is not built yet |
| Owen Ayotte | Active waitlists screen, win and lose notifications (#59, #60) | Mostly done: active waitlists and notifications screens (PRs #148, #151), a confirmation before leaving a lottery, and UI tests for notifications (PR #156). Esther helped finish some fixes (PR #155) |