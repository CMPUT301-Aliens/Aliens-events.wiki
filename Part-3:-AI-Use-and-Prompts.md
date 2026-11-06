## Harnoor (Owner Team : #3, #4, #5, #6, #14)

**Tool** Claude (Anthropic)


| Use | Prompt | Result |
|---|---|---|
| Debugging Koltin/Compose errors | "Check errors in this code" | fixed the errors using the explanations given |
| Step-by-step help for CampsiteEditActivity | "give me steps" | Followed the steps to build my lottery stories  |

## Janapriya (Owner Team : #15, #17, #32, #35, #41)

**Tool** Claude Code (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| Step-by-step help | "give me steps" | Followed the steps to build my lottery stories  |
| Testing and Wiki | "run the tests" | Ran tests before merging PRs and drafted Wiki pages |

## Edward (Entrant Team: #1, #2, #7, #21, #61)

**Tool** Claude (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| Merging two versions of the search screen | "is there a way to merge these two files all together, I want to keep the filter UI" | Merged filter UI, search bar and details navigation into one screen |
| Debugging Git and build errors | "why wont this run" | Added the missing Coil dependency and fixed the pull and merge steps |
| Writing unit tests | "write test cases for CampsiteController" | Added tests for location, guests and date range filtering |
| Implement firebase to code | "What are the steps to implement firebase so I can connect my profilescreen to store the data?" | showed the process to connect firebase to ui.


## Owen Ayotte (Entrant Team: #28, #29, #59, #60)

**Tool** Claude (Anthropic)

| Use | Prompt | Result |
|---|---|---|
| figuring out firestore implementation | "assume using kotlin firestore i want to append an item to the end of document if the document already exists and create the document then append to it if it does not exist yet. how do i do so" | notification loggging functions |
| figuring out how to read from firestore correctly |   ```.addOnSuccessListener { usersNotifications ->onSuccess(usersNotifications.toObject(mapOf<String, List<Notification>>))``` Trying to return the value of this mapOf for specific key string." | functions for reading from notification database |

## Esther Sim (Admin Team: #47, #62, #64, #49)

**Tool** Google Gemini

| Use | Prompt | Result |
|---|---|---|
| getting a list of objects from a Firestore document | "how do i convert the database date into a list if the items are grouped in a field in a single document?" | get all notifications function |
| writing tests | "can you write some test cases for my notification function, getting profiles/campsites, and deleting campsites?" | Usercontroller test file, CampsiteController test file, added tests to NotificationController test file |
| help with admin UI screens | "give me a guideline for the admin dashboard and admin logs screens" | admin logs screen, admin dashboard screen |