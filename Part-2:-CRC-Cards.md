# CRC Cards

## Campsite Cards

### BrowseCampsiteActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for searching Campsites by keywords | CampsiteController |
| Receives input for filtering Campsites by location, date, and number of guests | Displays the filtered list of Campsites |
|Show the filtered list of campsites | Filter |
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
| Keeps a campsites's ID  | User |
| Keeps a campsite's Name |  |
| Keeps a campsite's location | |
|  Keeps a campsite's maximum occupancy ||
| |Keeps a campsite's price per night|
|  Keeps a campsite's average rating ||
|  Keeps a campsite's promotional images||
|Keeps a campsite's rules and cancellation policy description||
|Keeps a campsite's Tags||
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
| Keeps a location  | User |
| Keeps a date range | Campsite |
| Keeps a number of  guests  | |



## Lottery Cards

### MyLotteriesActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for leaving a waiting list | LotteryController |
| Displays the lottiers an entrant has joined and their status | Lottery |
| Allows the entrant to claim a win in LotteryWinActivity| LotteryWinActivity |



### LotteryEditActivity

| Responsibilities | Collaborators |
| --- | --- |
| Receives input for Creating a lottery for one or more campsites | LotteryController |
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
| Check if waiting list is full before letting an entrant join the list | Lottery |
|Notifies the winners using the NotificationController |NotificationController|
| Notify the losers using NotificationController |CampsiteDetailsActivity|
| Validates and saves new or edited lotteries |MyLotteriesActivity|
|Adds or removes entrants from waiting list |LotteryEditActivity|
|Get the lotteries an entrant has joined and the entrants on a waiting list |LotteryManagementActivity|
||LotteryWinActivity|


### LotteryDB

| Responsibilities | Collaborators |
| --- | --- |
| Adds, updates, reads and deletes lotteries in Firebase Firestore database | LotteryController |
| Updates lottery's waiting list when an entrant joins or leaves | Lottery |
|Saves the winner and the lottery's status|DBConnector|
|Reads the lotteries a user has joined||



### Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Keeps the campsites in the lottery  | User |
| Keeps a lottery's owner |  Campsite |
| Keeps the registration period | |
|  Keeps the booking period||
| |Keeps the number of winners|
|  Keeps the waiting list capacity||
|Keeps the waiting list of entrants||
|Keeps the  list of winners||
|Keeps the lottery's status(open, drawn , closed)||





## Reservation Cards 

###  LotteryWinActivity

 | Responsibilities | Collaborators |
| --- | --- |
| Decline a lottery win |ReservationController|
|Show available dates after winning|LotteryController|
|Choose a campsite and dates when winning a multi-campsite lottery|Reservation|
|Confirm campsite rules before reservation|Campsite|
|Make a reservation|Lottery|
||ReservationDetailsActivity |

	
### MyReservationsActivity

| Responsibilities | Collaborators | 
| --- | --- | 
|View active reservations|ReservationController| 
|View past reservations|Reservation|
|Cancel a reservation |ReservationDetailsActivity|
|Download a cancellation as CSV|MessageActivity|
 

### ReservationDetailsActivity

| Responsibilities | Collaborators |
| --- | --- | 
|Download a reservation as CSV |ReservationController|
||Reservation |

### OwnerReservationActivity

|Responsibilities | Collaborators |
| --- | --- |
|View booked dates|ReservationController| 
|View cancelled reservations |Reservation|
|Reject a reservation|Campsite|
|View active reservation for my campsites|MessageActivity|
|View past reservations for campsites||



### ReservationController

|Responsibilities | Collaborators |
| --- | --- |
|Give a refund|ReservationDB|
|Check dates are free before reservation|Reservation|
|Move to past|Campsite|
|Send a reservation confirmation|NotificationController|
|Send a cancellation confirmation|ReserveActivity|
|Create a CSV file for reservation or cancellation |MyReservationsActivity|
||ReservationDetailsActivity|
||OwnerReservationsActivity|

 

### ReservationDB

|Responsibilities | Collaborators |
| --- | --- |
|Adds reservations to firestore| DBConnector|
|Updates a reservation status and refund status|Reservation|
|Reads an entrants reservation or the reservations for an owners campsites|ReservationController |
|Reads a campsites booked dates||



Reservation

|Responsibilities | Collaborators |
| --- | --- |

## User Cards

### ProfileActivity

 |Responsibilities | Collaborators |
| --- | --- |
| Upload a profile image| UserController|
|Delete profile|User |
|Opt out of notifications||
|Update profile||


### PolicyActivity

 |Responsibilities | Collaborators |
| --- | --- |
|View the app policy and guidelines|WelcomeActivity |

 Collaborators

### WelcomeActivity

 |Responsibilities | Collaborators |
| --- | --- |
|Switch to owner or entrant|UserController|
||User|
||BrowseCampsitesActivity|
||MyCampsitesActivity|
||AdminDashboardActivity|
||ProfileActivity|
||NotificationActivity|
||PolicyActivity |


### UserController

|Responsibilities | Collaborators |
| --- | --- |
| Identify user by their device|UserDB|
||User|
||WelcomeActivity|
||ProfileActivity|
||AdminDashboardActivity|
||AdminImagesActivity |


### UserDB

|Responsibilities | Collaborators | 
| --- | --- |
|Adds a user by their device ID , and reads a user by their device ID |DBConnector|
|Updates and deltes users |User,|
|Stores and deltes profiles images in firebase storage |UserController|
|Reads all users (for the admin)||



## Notification and message Cards

### NotificationInboxActivity

 |Responsibilities | Collaborators | 
| --- | --- |
|View my notifications received (entrant )|Notification|
||NotificationController|
||ReserveActivity|


### MessageActivity

 |Responsibilities | Collaborators | 
| --- | --- |
|Message an entrant who is reserving|MessageController|
||Message |


### NotificationController

|Responsibilities | Collaborators | 
| --- | --- |
|Log every notification for admin logs|NotificationDB|
|Skip notifications for user who opted out |Notification|
|Sends notification to its recipients|User|
|Sends owner’s notification to everyone on the waiting list|User|
||LotteryController|
||ReservationController|
|| NotificationActivity|
||WaitingListActivity,|
||AdminLogsActivity |
 

### MessageController

|Responsibilities | Collaborators | 
| --- | --- |
|Log every message for admin logs|MessageDB|
|Sends a message between owner and entrant|Message|
||MessageActivity|
||AdminLogsActivity |
 
	
### NotificationDB

|Responsibilities | Collaborators | 
| --- | --- |
| Saves notifications to firestore|DBConnector|
|Reads notifications by recipient ,by sender , or all of them|Notification|
||NotificationController |

 

### MessageDB

|Responsibilities | Collaborators |
| --- | --- |
|Saves messages to firestore|DBConnector|
|Reads messages from one conversation , or all messages|Message|
||MessageController |
 

Notification
 |Responsibilities | Collaborators |
| --- | --- |

Message
|Responsibilities | Collaborators |
| --- | --- |

Admin Cards

### AdminDashboardActivity
 |Responsibilities | Collaborators |
| --- | --- |
|Browse campsites |CampsiteController|
|Remove a campsite|UserController|
| Browse profiles|Campsite|
|Remove a profile | User |
|Remove an owner who violates policy||
 


### AdminImagesActivity
 |Responsibilities | Collaborators |
| --- | --- |
| Browse images |CampsiteController|
| Remove an image|UserController|
||Campsite|
||User |
 

 
### AdminLogsActivity
 |Responsibilities | Collaborators |
| --- | --- |
|View notification log |NotificationController,|
|View message log| MessageController|
||Notification|
|| Message|
 
 



### DBConnector

 |Responsibilities | Collaborators |
| --- | --- |
|Connects to firebase firestore and firebase storage|CampsiteDB|
||LotteryDB|
||ReservationDB|
||UserDB|
||NotificationDB|
||MessageDB |
    

