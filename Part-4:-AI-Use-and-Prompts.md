## Esther Sim (stories: #51, #110 #45, #27, #53)

**Tool** Google Gemini

| Use | Prompt | Result |
|---|---|---|
| fixing a failing test in campsiteUiTests | "i just tested all the ui tests and this one is the only one that fails in campsiteuitests: <added error message and code>" | Add scroll imports, Update searchScreenDisplaysCampsites() so it asserts the visible top nodes first, then scrolls the LazyColumn |
| fixing failing test in reservationControllerTest | "this line is givving an error in reservation controller test: private class FakeNotificationDB : NotificationDB { " | NotificationDB interface also requires saveIncomingNotification and saveOutgoingNotification |
| help with reservation popup screen | "can you help me with the Reservation Confirmation Popup screen?" | ReservationConfirmationDialog screen |

## Edward Bui (stories: #30, #31, #52, #58, Match Score bonus)

Tool: Claude (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| UI restyle to match storyboard | "How do I match the storyboard vs what we have on the current ui" | Shared AppComponents.kt and an updated theme/colours; screens restyled to the orange storyboard style |
| #58 cancellation confirmation | "What is the step-by-step to accomplish #58??" | Cancellation notification in ReservationController, plus CancellationConfirmationDialog with CSV download |
| Unit tests | "make tests for waitlist if they get into the lottery?" | LotteryWaitlistFlowTest, BookingRulesTest; extended ReservationControllerTest|

## Harnoor (stories: #13, #36–#40, #42, #44, available dates, images)
**Tool:** Claude (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| QR code (#13) | "How do I generate a campsite QR code with ZXing?" | QRCodeActivity + QR methods in CampsiteController |
| Dates + images | "How do I add available dates and free photo upload?" | AvailableDatesField, Base64 photos |
| Sent notifications (#44) | "How can owners see notifications they sent?" | SentNotificationsSection |
| Screen layouts (QRCodeActivity, OwnerReservationsActivity, RulesConfirmationDialog, SentNotificationsSection, AvailableDatesField) | "How should I lay out this screen to match the storyboard?" | Layout suggested by AI, then adapted to our storyboard |
| Debugging Kotlin/Compose errors in my screens | "Check errors in this code" | Fixed the errors using the explanations given |
| Step-by-step help for my Part 4 stories | "Give me steps" | Followed the steps to build the QR code, reservations, available dates and images |

## Owen Ayotte (stories: #28, #29, #59, #60)
**Tool:** Claude (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| Convert Date object to string representing time until that date | "have kotlin date() object. how to get string representation of how many days/hours/minutes date is in future" | getTimeUntilLotteryEnd function in campsiteDetailsScreen2 |
| Displaying waitlist on top of each other to be viewed | (MS PAINT DIAGRAM OF REQUESTED UI TEMPLATE) "Have list of kotlin class i want to display in this form, where blue is an image, yellow is a button, and all other colours are text. Need to display directly under other part of composible function" | WaitlistRow function in ActiveWaitlistsActivity |
| Reformat string to have all words start with a capital and replace underscores with spaces | 'Kotlin code that upon receiving a string of form "abc_def" outputs string of the form "Abc Def"' | else statement in NotificationRow |

## Owen Luo (Stories: #50, #54, #113, #112, #109, #26)
**Tool:** Gemini
| Use | Prompt | Result |
|---|---|---|
|Updates reviews page with new reviews|How can I constantly check for new reviews so I don't have to open and close the review page to see new ones|real time listener in CampsiteDetailsScreen.kt|
|Fixed back button navigation with admin menu|Why does pressing back after choosing entrant as an admin close the app|back naviagtion in AdminMenuActivity.kt, AdminDashboardActivity.kt and MainActivity.kt|

## Janapriya (stories: #16, #18, #33, #34, #43, #111)

**Tool:** Claude Code (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| Step-by-step help building my stories | "how many steps for 43", "ok let's start" | Followed the steps and code to build my stories, then tested them in the app |
| Checking my work and tests | "done, check my work" | Caught mistakes before pushing and added unit tests |
| Reviewing and testing teammates' work | "check my review for 136" | Found build errors and failing tests before merging; tested teammate's features |
| PR descriptions, messages and wiki | "check if my description covers everything" | PR descriptions, Discord messages, and the Sprint Planning page |