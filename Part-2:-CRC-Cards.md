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

 | Responsibilities | Collaborators |
| --- | --- |
| Decline a lottery win |ReservationController|
|Show available dates after winning|LotteryController|
|Choose a campsite and dates when winning a multi-campsite lottery|Reservation|
|Confirm campsite rules before reservation|Campsite|
|Make a reservation|Lottery|
||ReservationDetailsActivity |

	
### MyReservationsActivity:-

| Responsibilities | Collaborators | 
| --- | --- | 
|View active reservations|ReservationController| 
|View past reservations|Reservation|
|Cancel a reservation |ReservationDetailsActivity|
|Download a cancellation as CSV|MessageActivity|
 

### ReservationDetailsActivity:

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



### ReservationController:-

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

 

### ReservationDB:-

|Responsibilities | Collaborators |
| --- | --- |
|Adds reservations to firestore| DBConnector|
|Updates a reservation status and refund status|Reservation|
|Reads an entrants reservation or the reservations for an owners campsites|ReservationController |
|Reads a campsites booked dates||



Reservation

|Responsibilities | Collaborators |
| --- | --- |

## User Cards: 

### ProfileActivity:-

 |Responsibilities | Collaborators |
| --- | --- |
| Upload a profile image| UserController|
|Delete profile|User |
|Opt out of notifications||
|Update profile||


### PolicyActivity:-

 |Responsibilities | Collaborators |
| --- | --- |
|View the app policy and guidelines|WelcomeActivity |

 Collaborators: 

### WelcomeActivity:-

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


### UserController:-

|Responsibilities | Collaborators |
| --- | --- |
| Identify user by their device|UserDB|
||User|
||WelcomeActivity|
||ProfileActivity|
||AdminDashboardActivity|
||AdminImagesActivity |


### UserDB:-

|Responsibilities | Collaborators | 
| --- | --- |
|Adds a user by their device ID , and reads a user by their device ID |DBConnector|
|Updates and deltes users |User,|
|Stores and deltes profiles images in firebase storage |UserController|
|Reads all users (for the admin)||



## Notification and message Cards:

### NotificationActivity:-

 |Responsibilities | Collaborators | 
| --- | --- |
|View my notifications received (entrant )|Notification|
||NotificationController|
||ReserveActivity|


### MessageActivity:-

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
 

### MessageController:-

|Responsibilities | Collaborators | 
| --- | --- |
|Log every message for admin logs|MessageDB|
|Sends a message between owner and entrant|Message|
||MessageActivity|
||AdminLogsActivity |
 
	
### NotificationDB:-

|Responsibilities | Collaborators | 
| --- | --- |
| Saves notifications to firestore|DBConnector|
|Reads notifications by recipient ,by sender , or all of them|Notification|
||NotificationController |

 

### MessageDB:-

|Responsibilities | Collaborators |
| --- | --- |
|Saves messages to firestore|DBConnector|
|Reads messages from one conversation , or all messages|Message|
||MessageController |
 

Notification
 |Responsibilities | Collaborators |
| --- | --- |

Message:-
|Responsibilities | Collaborators |
| --- | --- |

Admin Cards: 

### AdminDashboardActivity:-
 |Responsibilities | Collaborators |
| --- | --- |
|Browse campsites |CampsiteController|
|Remove a campsite|UserController|
| Browse profiles|Campsite|
|Remove a profile | User |
|Remove an owner who violates policy||
 


### AdminImagesActivity:-
 |Responsibilities | Collaborators |
| --- | --- |
| Browse images |CampsiteController|
| Remove an image|UserController|
||Campsite|
||User |
 

 
### AdminLogsActivity:-
 |Responsibilities | Collaborators |
| --- | --- |
|View notification log |NotificationController,|
|View message log| MessageController|
||Notification|
|| Message|
 
 



### DBConnector:-

 |Responsibilities | Collaborators |
| --- | --- |
|Connects to firebase firestore and firebase storage|CampsiteDB|
||LotteryDB|
||ReservationDB|
||UserDB|
||NotificationDB|
||MessageDB |
    

