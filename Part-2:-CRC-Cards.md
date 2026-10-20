# CRC Cards

## Campsite Cards

### BrowseCampsiteActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for searching Campsites by keywords | CampsiteController |
| Receives input for filtering Campsites by location, date, and number of guests | Displays the filtered list of Campsites |
|Shows the filtered list of campsites | Filter |
|Displays summary for each campsite(name, location, maximum occupancy, ratings) | CampsiteDetailsActivity |
|Allows the user to scan a campsite's promotion QR code by opening the QRScannerActivity|QRScannerActivity|


### CampsiteDetailsActivity

| Responsibilities | Collaborators |
| --- | --- |
| Displays the Campsite's details(name,price,maximum occupancy, rules, rating) | CampsiteController |
| Displays the campsite's location on map | Campsite |
|Receives input for rating the campsite | LotteryController |
|Receives input for joining the campsite's lottery waiting list | Rating |
||Lottery|
|Allows the user to open QRScannerActivity|QRScannerActivity|



### QRScannerActivity

| Responsibilities | Collaborators |
| --- | --- |
| Scans a campsite's promotional QR code | CampsiteController |
| Opens the scanned campsite in CampsiteDetailsActivity | CampsiteDetailsActivity |


### OwnerDashboardActivity

| Responsibilities | Collaborators |
| --- | --- |
| Allows the owner to register a campsite in CampsiteEditActivity | CampsiteController |
| Displays a list of owner's campsites | Campsite |
| Allows the owner to open a campsite's QR code, lottery, or reservations information| CampsiteEditActivity |
| | QRCodeActivity |
||LotteryEditActivity|
||OwnerReservationsActivity|


### CampsiteEditActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input from owner for a campsite's details | CampsiteController |
| Receives input to upload promotional images | Campsite |
| Receives input to set campsite's map location | |
| Receives input to set campsites available dates | |
|Receives input to publish/post a campsite ||
| Receives input to update an existing campsite's details ||
| Displays campsite details for owner's campsites||


### QRCodeActivity

| Responsibilities | Collaborators |
| --- | --- |
| Displays the campsite's QR code for owner to print it | CampsiteController |
| Receives input to download the QR code as an image| Campsite |


### CampsiteController

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for a campsite | CampsiteDB |
| Recalculates a campsite's average rating after a new rating is added | Campsite |
|  Saves a new rating| Rating|
| Removes a campsite or a promotional image for the admin |Filter |
| Validates and saves a new campsite |BrowseCampsiteActivity|
|  Reads campsites or owner's campsites from CampsiteDB|CampsiteDetailsActivity|
|  Filters campsites |QRScannerActivity|
|Searches campsites using keyword|AdminDashboardActivity|
||AdminImagesActivity|
||OwnerDashboardActvity|
||CampsiteEditActivity|
||QRCodeActivity|


### CampsiteDB

| Responsibilities | Collaborators |
| --- | --- |
| Adds, updates, reads and deletes campsites in Firebase Firestore database | CampsiteController |
| Reads all campsites, or an owner's campsites | Campsite |
| Stores and deletes promotional images in Firebase Firestore database | Rating|
| Adds and reads ratings |DBConnector |


### Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Keeps a campsite's ID  | User |
| Keeps a campsite's name |  |
| Keeps a campsite's location | |
|  Keeps a campsite's maximum occupancy ||
| |Keeps a campsite's price per night|
|  Keeps a campsite's average rating ||
|  Keeps a campsite's promotional images||
|Keeps a campsite's rules and cancellation policy description||
|Keeps a campsite's tags||
|Keeps a list of a campsite's available dates||
|Keeps the campsite's owner||
|Keeps a campsite's QR code||
|Keeps a campsite's published status||
|Keeps the campsite's co-ordinates||
|Keeps campsite's description(amenities)||


### Rating

| Responsibilities | Collaborators |
| --- | --- |
| Keeps the entrant who gave the rating  | User |
| Keeps the campsite being rated | Campsite |
| Keeps a rating score | |

### Filter

| Responsibilities | Collaborators |
| --- | --- |
| Keeps a location  | |
| Keeps a date range | |
| Keeps a number of  guests  | |



## Lottery Cards

### MyLotteriesActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for leaving a waiting list | LotteryController |
| Displays the lotteries an entrant has joined and their status | Lottery |
| Allows the entrant to claim a win in LotteryWinActivity| LotteryWinActivity |



### LotteryEditActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for creating a lottery for one or more campsites | LotteryController |
| Receives input to set the registration period  | Campsite |
| Receives input to set the booking period |Lottery |
| Receives the number of winners | |
|Receives the waiting list capacity ||
|Receives input for updating an existing lottery ||



### LotteryManagementActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for sending a notification to waiting list entrants | LotteryController |
| Displays the notifications the owner has sent | NotificationController |
|Displays the entrants on a lottery's waiting list| Lottery|
||Notification|


### LotteryController

| Responsibilities | Collaborators |
| --- | --- |
| Selects/draws winners when the registration period ends| LotteryDB |
| Checks if the waiting list is full before letting an entrant join the list | Lottery |
|Notifies the winners using the NotificationController |NotificationController|
| Notifies the losers using NotificationController |CampsiteDetailsActivity|
| Validates and saves new or edited lotteries |MyLotteriesActivity|
|Adds or removes entrants from waiting list |LotteryEditActivity|
| Gets the lotteries an entrant has joined and the entrants on a waiting list |LotteryManagementActivity|
||LotteryWinActivity|


### LotteryDB

| Responsibilities | Collaborators |
| --- | --- |
| Adds, updates, reads, and deletes lotteries in the Firebase Firestore database | LotteryController |
| Updates a lottery's waiting list when an entrant joins or leaves | Lottery |
|Saves the winner and the lottery's status | DBConnector|
|Reads the lotteries a user has joined||



### Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Keeps the campsites in the lottery  | User |
| Keeps a lottery's owner |  Campsite |
| Keeps the registration period | |
|  Keeps the booking period||
|Keeps the number of winners| |
|  Keeps the waiting list capacity||
|Keeps the waiting list of entrants||
|Keeps the list of winners||
|Keeps the lottery's status(open, drawn , closed)||





## Reservation Cards 

###  LotteryWinActivity

 | Responsibilities | Collaborators |
| --- | --- |
| Receives input for declining a lottery win |ReservationController|
|Displays the available dates after winning |LotteryController|
|Receives input for choosing a campsite and dates when winning a multi-campsite lottery |Reservation|
|Asks the entrant to confirm the campsite rules before reserving |Campsite|
|Receives input for making a reservation |Lottery|
|| ReservationDetailsActivity |

	
### MyReservationsActivity

| Responsibilities | Collaborators | 
| --- | --- | 
|Displays entrant's active reservations |ReservationController| 
| Displays entrant's past reservations |Reservation|
|Receives input for cancelling a reservation |ReservationDetailsActivity|
|Receives input for downloading a cancellation as CSV |MessageActivity|
|Allows an entrant to open a reservation in ReservationDetailsActivity||
|Allows the entrant to message the owner in MessageActivity||
 

### ReservationDetailsActivity

| Responsibilities | Collaborators |
| --- | --- | 
|Receives input for downloading a reservation as CSV |ReservationController|
|Displays the reservation confirmation and booking reference |Reservation |
|Displays the booking details||

### OwnerReservationActivity

|Responsibilities | Collaborators |
| --- | --- |
|Displays the booked dates for the owner's campsites |ReservationController| 
|Displays the cancelled reservations for the owner's campsites |Reservation|
|Receives input for rejecting a reservation| Campsite|
|Displays the active reservation for my campsites for the owner's campsites |MessageActivity|
|Displays the  past reservations for campsites for the owner's campsites||
|Allows owner to message a guest in MessageActivity | |



### ReservationController

|Responsibilities | Collaborators |
| --- | --- |
|Marks a rejected reservation as a refund |ReservationDB|
| Checks that the dates are free before reserving |Reservation|
|Marks a reservation as past after its dates have passed|Campsite|
|Sends a reservation confirmation using NOtificationController |NotificationController|
|Sends a cancellation confirmation using NotificationController|LotteryWinActivity|
|Creates a CSV file of a reservation or cancellation |MyReservationsActivity|
|Saves a new reservation|ReservationDetailsActivity|
|Cancels or rejects a reservation|OwnerReservationsActivity|

 

### ReservationDB

|Responsibilities | Collaborators |
| --- | --- |
|Adds reservations to Firestore | DBConnector|
|Updates a reservation's status (cancelled, rejected, past) and refund status |Reservation|
|Reads an entrant's reservations or the reservations for an owner's campsites |ReservationController |
|Reads a campsite's booked dates||



### Reservation

|Responsibilities | Collaborators |
| --- | --- |
|Keeps the entrant who made the reservation|User|
|Keeps the reserved campsite |Campsite|
|Keeps the reserved dates||
|Keeps the number of guests||
|Keeps the reservation's status(active,past,cancelled)||
|Keeps whether the entrant accepted the campsite rules||
|Keeps the refund status||


## User Cards

### ProfileActivity

 |Responsibilities | Collaborators |
| --- | --- |
| Receives input for uploading a profile image| UserController|
|Receives input for deleting a profile |User |
|Receives input for opting out of notifications||
|Receives input for updating a profile||


### PolicyActivity

 |Responsibilities | Collaborators |
| --- | --- |
|Displays the app policy and guidelines| WelcomeActivity |
|Allows the user to go back to the WelcomeActivity screen| |

 

### WelcomeActivity

 |Responsibilities | Collaborators |
| --- | --- |
|Receives input to switch between owner, entrant, or admin |UserController|
|Displays the sign-in application |User|
|Allows the user to switch between screens |BrowseCampsitesActivity|
||OwnerDashboardActivity|
||AdminDashboardActivity|
||ProfileActivity|
||NotificationInboxActivity|
||PolicyActivity |


### UserController

|Responsibilities | Collaborators |
| --- | --- |
| Identify user by their device |UserDB|
|Validates and saves profile changes |User|
|Saves the user's notification preference to turn on/off |WelcomeActivity|
|Deletes a profile |ProfileActivity|
|Switches the user's modes between admin, entrant, or owner |AdminDashboardActivity|
|Get all profiles or remove profiles, owners, or images |AdminImagesActivity |


### UserDB

|Responsibilities | Collaborators | 
| --- | --- |
|Adds a user by their device ID, and reads a user by their device ID |DBConnector|
|Updates and deletes users |User|
|Stores and deletes profile images in Firebase Storage |UserController|
|Reads all users (for the admin)||

### User

|Responsibilities | Collaborators |
| --- | --- |
|Keeps the user's device ID||
| Keeps the user's name||
|Keeps the user's email||
|Keeps the user's phone number||
|Keeps the user's profile image||
|Keeps the user's notification preference||
|Keeps the user's role(entrant, owner, admin)||



## Notification and message Cards

### NotificationInboxActivity

 |Responsibilities | Collaborators | 
| --- | --- |
|Displays the notifications the user has received |Notification|
|Allows the user to open LotteryWinActivity from win notification |NotificationController|
||LotteryWinActivity|


### MessageActivity

 |Responsibilities | Collaborators | 
| --- | --- |
|Receives input for sending a message |MessageController|
|Displays the conversation between the owner and the entrant |Message |


### NotificationController

|Responsibilities | Collaborators | 
| --- | --- |
|Records every notification for admin logs |NotificationDB|
| Skips users who have opted out of notifications |Notification|
|Sends a notification to its recipients|User|
|Sends an owner’s notification to everyone on a lottery's waiting list|LotteryController|
|Gets a user's received notifications, an owner's sent notifications, or all notifications |ReservationController|
|| NotificationInboxActivity|
||LotteryManagementActivity,|
||AdminLogsActivity |
 

### MessageController

|Responsibilities | Collaborators | 
| --- | --- |
|Records every message for admin logs |MessageDB|
|Sends a message between an owner and an entrant |Message|
|Get the messages for one conversation |MessageActivity|
|Gets all messages for the admin |AdminLogsActivity |
 
	
### NotificationDB

|Responsibilities | Collaborators | 
| --- | --- |
| Saves notifications to Firestore | DBConnector |
|Reads notifications by recipient, by sender, or all of them |Notification|
||NotificationController |

 

### MessageDB

|Responsibilities | Collaborators |
| --- | --- |
|Saves messages to Firestore | DBConnector |
|Reads messages from one conversation, or all messages |Message|
||MessageController |
 

Notification
 |Responsibilities | Collaborators |
| --- | --- |
|Keeps the sender |User|
|Keeps the recipients||Lottery
|Keeps the message |Reservation|
|Keeps the type(won, lost, reservation confirmation, cancellation, confirmed, owner announcement)||
| Keeps the timestamp||


Message
|Responsibilities | Collaborators |
| --- | --- |
|Keeps the sender |User|
|Keeps the receiver |Reservation|
|Keeps the text||
|Keeps the timestamp||


Admin Cards

### AdminDashboardActivity
 |Responsibilities | Collaborators |
| --- | --- |
|Displays all registered campsites |CampsiteController|
|Receives input for removing a campsite|UserController|
| Displays all profiles |Campsite|
|Receives input for removing a profile | User |
|Receives input for removing an owner who violates policy||
 


### AdminImagesActivity
 |Responsibilities | Collaborators |
| --- | --- |
| Displays all uploaded images |CampsiteController|
| Receives input for removing an image|UserController|
||Campsite|
||User |
 

 
### AdminLogsActivity
 |Responsibilities | Collaborators |
| --- | --- |
|Displays the log of all notifications |NotificationController|
|Displays the log of all messages| MessageController|
||Notification|
|| Message|
 
 



### DBConnector

 |Responsibilities | Collaborators |
| --- | --- |
|Connects to Firebase Firestore storage | CampsiteDB |
||LotteryDB|
||ReservationDB|
||UserDB|
||NotificationDB|
||MessageDB |
    

