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