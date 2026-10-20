# CRC Cards

## Campsite Cards:

### BrowseCampsiteActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Search Campsites | CampsiteController |
| Filter Campsites by location , date , and number of guests | Campsite |
|Show the filtered list of campsites | Filter |
|Show campsite summary | CampsitDetailsActivity |
||QRScannerActivity|


### CampsiteDetailsActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Show Campsite details | CampsiteController |
| Show campsite location on map | Campsite |
|Rate a campsite | LotteryController |
|Join a lottery waiting list | Rating |
||Lottery|
||QRScannerActivity|



### QRScannerActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Scan QR code and open the campsite | CampsiteController |
| | CampsiteDetailsActivity |


### MyCampsiteActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Register a campsite | CampsiteController |
| View a list of campsites | Campsite |
| | CampsiteDetailsActivity |
| | QRCodeActivity |
||LotteryActivity|
||OwnerReservationsActivity|


### CampsiteEditActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Enter a Campsite's details | CampsiteController |
| Upload promotional images | Campsite |
| Set campsite map location | |
| Set campsites availability | |
|Publish/Post a campsite ||
| Update campsite details ||
| View campsite details ||


### QRCodeActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Show QR code | CampsiteController |
| | Campsite |


### CampsiteController:-

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for a campsite | CampsiteDB |
| Calculate a campsite's rating after a new rating is added | Campsite |
|  | Rating|
|  |Filter |
| |BrowseCampsiteActivity|
|  |CampsiteDetailsActivity|
|  |QRScannerActivity|
||AdminDashboardActivity|
||AdminImagesActivity|


### CampsiteDB:-

| Responsibilities | Collaborators |
| --- | --- |
| Adds, updates, reads and deletes campsites in Firebase Firestore database | CampsiteController |
| Reads all campsites, or owner's camspites | Campsite |
| Stores and deletes promotional images in Firebase Firestore database | Rating|
| Adds and reads ratings |DBConnector |


### Campsite:-

| Responsibilities | Collaborators |
| --- | --- |
| Keeps a user's ID  | User |
| Keeps a user's Name |  |
| Keeps a campsite's location | |
|  Keeps a campsite's maximum occupancy limit||
| |Keeps a campsite's price per night|
|  Keeps a campsite's average rating ||
|  Keeps a campsite's promotional images||
|Keeps a campsite's rules and cancellation policy description||
|Keeps a campsite's Tags||
|Keeps a list of a campsite's available dates||
|Keeps a record of camspite's owner||
|Keeps a campsite's QR code||
|Keeps a campsite's published status record||


### Rating:-

| Responsibilities | Collaborators |
| --- | --- |
| Keeps an entrant's information  | User |
| Keeps a campsite's details | Campsite |
| Keeps a campsite's rating score | |

### User:-

| Responsibilities | Collaborators |
| --- | --- |
| Keeps a campsite's location  | User |
| Keeps a campsite's list of available dates | Campsite |
| Keeps details of a campsite's guest limit | |



## Lottery Cards:

### MyLotteryActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Leaving a waiting list | LotteryController |
| View waiting list a entrant has joined form entrants perpective | Lottery |
| | ReserveActivity |



### LotteryEditActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Create a lottery for one or more campsite's | LotteryController |
| Set the registration period  | Campsite |
| Set the booking period |Lottery |
| Set a number of winners | |
|Set the waiting capacity ||
| Update a lottery ||



### WaitingListActivity:-

| Responsibilities | Collaborators |
| --- | --- |
| Send a notfication to waiting list entrants | LotteryController |
| View a sent notifcation | NotificationController |
|View the entrants on a lottery's waiting list| Lottery|
||Notification|


### LotteryController:-

| Responsibilities | Collaborators |
| --- | --- |
| Select/draw winners when the registration period ends| LotteryDB |
| Check if waiting list is full before letting an entrant join the list | Lottery |
|Notifiy the winners |NotificationController|
| Notify the losers |CampsiteDetailsActivity|
|  |MyLotteryActivity|
||LotteryEditActivity|
||WaitingListActivity|
||ReserveActivity|


### LotteryDB:-

| Responsibilities | Collaborators |
| --- | --- |
| Adds, updates, reads and deletes lotteries in Firebase Firestore database | LotteryController |
| Updates lotteries waiting list when an entrant joins or leaves | Lottery |
|Saves winner and the lottery status|DBConnector|
|Reads the lotteries a user has joined||



### Lottery:-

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
|




## Reservation Cards: 

###  ReserveActivity:- 

  Responsibility :-
* Decline a lottery win 
* Show available dates after winning
* Choose a campsite and dates when winning a multi-campsite lottery
* Confirm campsite rules before reservation
* Make a reservation

  Collaborators: ReservationController, LotteryController, Reservation, Campsite, Lottery, ReservationDetailsActivity 
	
### MyReservationsActivity:-

 Responsibility :- 
   
* View active reservations 
* View past reservations
* Cancel a reservation 
* Download a cancellation as CSV

   Collaborators: ReservationController, Reservation, ReservationDetailsActivity, MessageActivity 

### ReservationDetailsActivity:

 Responsibility :-

* Download a reservation as CSV 
   Collaborators: ReservationController, Reservation 

### OwnerReservationActivity

 Responsibility :-
* View booked dates 
* View cancelled reservations 
* Reject a reservation
* View active reservation for my campsites
* View past reservations for campsites

   Collaborators: ReservationController, Reservation, Campsite, MessageActivity 




### ReservationController:-

 Responsibility :-

* Give a refund
* Check dates are free before reservation
* Move to past
* Send a reservation confirmation
* Send a cancellation confirmation
* Create a CSV file for reservation or cancellation 

   Collaborators: ReservationDB, Reservation, Campsite, NotificationController, ReserveActivity, MyReservationsActivity, ReservationDetailsActivity, OwnerReservationsActivity 

### ReservationDB:-

 Responsibility :-

* Adds reservations to firestore
* Updates a reservation status and refund status
* Reads an entrants reservation or the reservations for an owners campsites
* Reads a campsites booked dates

   Collaborators: DBConnector, Reservation, ReservationController 

Reservation

Responsibility :-

## User Cards: 

### ProfileActivity:-

 Responsibility :-

* Upload a profile image
* Delete profile
* Opt out of notifications
* Update profile

 Collaborators: UserController, User 

### PolicyActivity:-

 Responsibility :-
* View the app policy and guidelines

 Collaborators: WelcomeActivity 

### WelcomeActivity:-

 Responsibility :- 

* Switch to owner or entrant

 Collaborators: UserController, User, BrowseCampsitesActivity, MyCampsitesActivity, AdminDashboardActivity, ProfileActivity, NotificationActivity, PolicyActivity 

### UserController:-

 Responsibility :-

* Identify user by their device

 Collaborators: UserDB, User, WelcomeActivity, ProfileActivity, AdminDashboardActivity, AdminImagesActivity 

### UserDB:-

 Responsibility :-

* Adds a user by their device ID , and reads a user by their device ID 
* Updates and deltes users 
* Stores and deltes profiles images in firebase storage 
* Reads all users (for the admin)

 Collaborators: DBConnector, User, UserController 


## Notification and message Cards:

### NotificationActivity:-

 Responsibility :-

* View my notifications received (entrant )

Collaborators: NotificationController, Notification, ReserveActivity 

### MessageActivity:-

 Responsibility :-

* Message an entrant who is reserving

 Collaborators: MessageController, Message 

### NotificationController

 Responsibility :-

* Log every notification for admin logs
* Skip notifications for user who opted out 
* Sends notification to its recipients
* Sends owner’s notification to everyone on the waiting list
 
 Collaborators: NotificationDB, Notification, User, LotteryController, ReservationController, NotificationActivity, WaitingListActivity, AdminLogsActivity 

### MessageController:-

 Responsibility :-

* Log every message for admin logs
* Sends a message between owner and entrant
 
Collaborators: MessageDB, Message, MessageActivity, AdminLogsActivity 
	
### NotificationDB:-

 Responsibility :-

* Saves notifications to firestore
* Reads notifications by recipient ,by sender , or all of them
 
Collaborators: DBConnector, Notification, NotificationController  

### MessageDB:-

 Responsibility :-

* Saves messages to firestore
* Reads messages from one conversation , or all messages
 
Collaborators: DBConnector, Message, MessageController 

Notification
 Responsibility :-

Message:-
Responsibility :-

Admin Cards: 

### AdminDashboardActivity:-
 Responsibility :-
* Browse campsites 
* Remove a campsite
* Browse profiles
* Remove a profile 
* Remove an owner who violates policy
 
Collaborators: CampsiteController, UserController, Campsite, User 

### AdminImagesActivity:-
 Responsibility :-
* Browse images 
* Remove an image
 
Collaborators: CampsiteController, UserController, Campsite, User 

 
### AdminLogsActivity:-
 Responsibility :-
* View notification log 
* View message log
 
Collaborators: NotificationController, MessageController, Notification, Message   



### DBConnector:-

 Responsibility :-
* Connects to firebase firestore and firebase storage
    
 Collaborators: CampsiteDB, LotteryDB, ReservationDB, UserDB, NotificationDB, MessageDB 
