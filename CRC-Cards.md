                       **Package name: auth**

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



					









                                      **Package name:db**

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



Package Name : payment

Class Name : FareCalculator

Responsibilities
Collaborators
1. Calculates the rides fare
2. Calculates the profit for the driver
3. Calculates the commission for the platform.



Class Name : PaymentManager

Responsibilities
Collaborators
1. Transfers the money to the driver and the platform and then books a ride.
2. Checks the balance,if the money transfer is accurate or not

1. AccessDB
2. FareCalculator












Package name: roles

Class Name:Profile
Responsibilities
Collaborators
1. Welcomes the user



Class Name:ProfileServlet

Responsibilities
Collaborators
1. Serves the profile page for user (Admin, Rider and Driver)
2. Serves the profile page to the user based on his account type (Admin, Rider and Driver)
1. Admin
2. Driver
3. Rider
4. Profile



Class Name:UpdateProfileServlet

Responsibilities
Collaborators
1. Updates a driver’s or rider’s password
1. AccessDB
2. Rider
3. Driver





Class Name:User

Responsibilities
Collaborators
1. Stores and returns username of a user
2. Stores and returns name of a user
3. Stores and returns mobile number of a user
4. Stores and returns balance of a user







Package Name : roles.admin

Class Name : Admin
Super Class : User
Responsibilities
Collaborators
1. Knows information about the admin.
2. Approves the registration of the driver.
3. Provides a list of drivers that have not been approved yet.

1. AccessDB

Class Name : ApproveDriverServlet

Responsibilities
Collaborators
1. Serves a list of all unverified drivers to the admin.
2. Performs approval of driver by the admin.
1. Admin























Package name: roles.rider

Class Name:Booking

Responsibilities
Collaborators
1. Books the required cab

1. BookingServlet
2. PaymentManager
					
Class Name:BookingServlet

Responsibilities
Collaborators
1. Handles request to book a cab	
2. Reads the user information
3. Reads the booking information

1. Booking

					

Class Name:Rider
Super Class:User

Responsibilities
Collaborators
1. Knows information about user
2. Registers a user as rider

1. AccessDB
					
Class Name:RegisterRiderServlet

Responsibilities
Collaborators
1. Reads the information entered by a user.			

1. Rider			
					






Package Name : roles.driver

Class Name : Driver
Super Class: User
Responsibilities
Collaborators
1. Knows information about driver.
2. Registers the driver 
3. Provides a list of rides that have not been accepted by any driver.
4. Confirms the drivers username with the bookingId as entered in the database.

1. AccessDB

Class Name : ConfirmMatchServlet

Responsibilities
Collaborators
1. Cross-checks the driver’s username with the bookingId and ensures that only a driver can access this feature. 
1. Driver


Class Name : RegisterDriverServlet

Responsibilities
Collaborators
1. Reads the information entered by the user who wants to register as a driver.
2. Register the driver.
1. Driver


Class Name : DisplayQueuedRidesServlet

Responsibilities
Collaborators
1. Serves a list of rides that have not been accepted by any drivers yet and ensures that only a driver can access this feature. 
1. Driver

