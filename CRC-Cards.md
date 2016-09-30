##**Package name: auth**

**Class Name: InitialiseApp**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Establishes connection with the Database     |  AccessDB            |

**Class Name: Login**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Returns the user object     |  AccessDB            |
| Allows a user to login to to the system | User |



**Class Name: LoginServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Reads the username, password and usertype   |  User           |
|Creates a new session for the User|  Login|

			
**Class Name: LogoutServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Invalidates an existing session   |             |



					









##**Package name: db**



**Class Name: AccessDB**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Establishes connectivity with the Database     | User            |
|Encrypts passwords|Admin|
|Adds a new user’s information to the database |Driver |
| Updates a password change in the database for all user types| Rider|
|Updates database when a new ride is booked||
|Returns user information read from the database||
|Returns a list of unregistered drivers to the admin obtained from the database.||
|Approves unregistered driver||
|Returns a list of rides that have not been matched by any driver yet||
|Confirms the match between the Booking-Id and the driver’s username and does the payment transaction between the driver and the rider||
|Allows the users to login||
|Returns the sum of fares for all the booked cabs||



##**Package Name : payment**


**Class Name : FareCalculator**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Calculates the rides fare   |           |
|Calculates the profit for the driver| |
|Calculates the commission for the platform||

**Class Name : PaymentManager**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Transfers the money to the driver and the platform and then books a ride   |   AccessDB        |
|Checks the balance,if the money transfer is accurate or not|FareCalculator |
 


##**Package name: roles**


**Class Name:Profile**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Welcomes the user   |    |

**Class Name: ProfileServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Serves the profile page for user (Admin, Rider and Driver)   |  Admin  |
|Serves the profile page to the user based on his account type (Admin, Rider and Driver)|Driver|
|| Rider|
||Profile|
 


**Class Name: UpdateProfileServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Updates a driver’s or rider’s password  | AccessDB |
||Rider|
|| Driver|
 


**Class Name:User**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Stores and returns username of a user |  |
|Stores and returns name of a user||
|Stores and returns mobile number of a user| |
|Stores and returns balance of a user||




##**Package Name : roles.admin**


**Class Name : Admin**

Super Class : User

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Knows information about the admin |  AccessDB |
|Approves the registration of the driver||
|Provides a list of drivers that have not been approved yet| |

**Class Name : ApproveDriverServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Serves a list of all unverified drivers to the admin. |  Admin |
|Performs approval of driver by the admin.||



##**Package name: roles.rider**


**Class Name: Booking**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Books the required cab | BookingServlet |
|| PaymentManager|

					
**Class Name: BookingServlet**


| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Handles request to book a cab | Booking |
|Reads the user information| |
|Reads the booking information||
					

**Class Name:Rider**

Super Class:User

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Knows information about user | AccessDB |
|Registers a user as rider||

			
**Class Name: RegisterRiderServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Reads the information entered by a user | Rider |
		
##**Package Name : roles.driver**


**Class Name : Driver**

Super Class: User

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Knows information about driver| AccessDB |
|Registers the driver||
|Provides a list of rides that have not been accepted by any driver||
|Confirms the drivers username with the bookingId as entered in the database||

**Class Name : ConfirmMatchServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Cross-checks the driver’s username with the bookingId and ensures that only a driver can access this feature |Driver|

**Class Name : RegisterDriverServlet**

| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
|Reads the information entered by the user who wants to register as a driver |Driver|
|Register the driver||


**Class Name : DisplayQueuedRidesServlet**


| Responsibilities                             | Collaborators        |
|:---------------------------------------------|:---------------------|
| Serves a list of rides that have not been accepted by any drivers yet and ensures that only a driver can access this feature|Driver|
