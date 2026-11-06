## How we split the work

We split into 3 teams, one for each kind of user in the app. Each team's stories have a matching label on GitHub: User, Owner, or Admin.

| Team | Members | Stories for the halfway checkpoint |
|---|---|---|
| User team (entrants) | Edward, Mudit, Owen Ayotte | Profiles, device ID, and notification opt-out (#1, #2, #7, #61). Searching and browsing campsites (#20, #21, #22, #23, #24). Joining and leaving the waitlist (#28, #29). Win and lose notifications (#59, #60) |
| Owner team (campsite owners) | Harnoor, Janapriya | Registering and managing campsites (#3, #4, #5, #6, #14). Creating lotteries, viewing the waitlist, and drawing winners (#15, #17, #32, #35, #41) |
| Admin team (administrators) | Esther, Owen Luo | Browsing and removing campsites, profiles, owners, and images (#46, #47, #48, #62, #63, #64, #65). Notification logs (#49) |

Harnoor also set up Firebase and DBConnector for the whole team.

Each row shows what one team member planned for a weekly sprint at its start, and how it went.

## Sprint 1 (Oct 26 – Nov 1)

| Who | User stories planned | Update |
|---|---|---|
| Harnoor | Firebase setup for the team. US 02.01.01 (#3), US 02.01.02 (#4), US 02.01.03 (#5), US 02.01.04 (#6), US 02.03.01 (#14) | Firebase and Firestore set up with DBConnector (PR #66) |
| Janapriya | US 02.04.01 (#15), US 02.04.03 (#17), US 02.04.05 (#32) | Started the lottery model, database, controller, and form (PR #67) |
| Esther | UML class diagram for the team  | Worked on the UML class diagram |
| Owen Luo | UML class diagram for the team  | Worked on the UML class diagram |

## Sprint 2 (Nov 2 – Nov 8)

| Who | User stories planned | Update |
|---|---|---|
| Harnoor | Finish #3, #4, #5, #6, #14 | All 5 done: campsite model, controller, form, owner dashboard, comments, and tests (PRs #68, #69, #93, #96) |  |
| Edward | US 01.09.01 (#7), US 01.07.03 (#1), US 01.10.01 (#61), US 01.08.01 (#2), US 01.01.02 (#21) | All 5 done: user model, device ID sign-in, profile screen (edit, delete, notification opt-out), search filters, and tests (PRs #70, #73, #76, #91, #92)|
| Esther | US 03.04.01 (#47), US 03.08.01 (#49), US 03.02.01 (#62), US 03.05.01 (#64) | All 4 done: admin dashboard for browsing campsites and profiles, removing profiles, notification logs screen, and tests (PRs #74, #79, #88, #90)|
| Owen Luo | US 03.01.01 (#46), US 03.07.01 (#48), US 03.03.01 (#63), US 03.06.01 (#65) | All 4 done: removing campsites, removing owners along with their campsites and lotteries, image gallery with delete, and tests (PRs #75, #78, #80, #84, #95) |
| Owen Ayotte | US 01.02.01 (#28), US 01.02.02 (#29), US 01.03.01 (#59), US 01.03.02 (#60) | In progress: notification database, controller, and tests done (PRs #82, #86), and a waitlists screen started on his branch. All 4 stories (#28, #29, #59, #60) moved to the final checkpoint|
| Mudit | US 01.01.01 (#20), US 01.01.03 (#22), US 01.01.04 (#23), US 01.01.05 (#24) | All 4 done: search, filtered list, summary, and details (PR #85) ||
| Janapriya | Finish #15, #17, #32. US 02.09.01 (#41), US 02.05.01 (#35) | All 5 done: lottery form with validation, loading a saved lottery, waitlist screen, automatic winner draw, and tests (PRs #77, #83, #87, #94) |