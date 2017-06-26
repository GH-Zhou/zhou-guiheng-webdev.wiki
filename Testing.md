# Users
1. **Anonymous user**, a user who can only search the flight statuses.
2. **admin**.
3. **alice**, a passenger.
4. **bob**, a crew member.

# Test i: A user related to another user
## Test Example

   **alice** left an message to **admin**, and **admin** replied to that message.

Steps:
1. Log in as **alice** (#!/login), and you'll be redirected to the profile page (#!/profile) of **alice**;
2. Scroll down to the input box labeled as "Chat with", enter **admin**, hit "Go", and you'll reach the chat page (#!/chat_with/admin);
3. Write something like "Hello, admin!" and click on **PLUS** button to send;
4. Open a new page in **incognito**, log in as **admin**, enter **alice** and click on "Go" to view the message **alice** just send;
5. Write something and click on **PLUS** button to reply;
6. In the browser of **alice**, she should see the message from **admin**.
(The current logged-in user can edit his/her own messages by hitting **PENCIL** button and do some modifications, then click on **OK** button to update. He/she can also delete his/her own messages.)

# Test ii: A user searches for list of domain objects that match a criteria

## Test Example

   **alice** searches the flight statuses by airport and a list of flights from this airport is shown.

Steps:
1. Log in as **alice**, click on "Flight Status" in the top navigation bar, and you'll be redirected to "Find Flight Statuses" page.
2. "by Airport" tab is set as default. Enter a valid **Airport** code (e.g. FRA, standing for Frankfurt), select a valid **Date** and **Time** (e.g. 09:00), choose either **Departures** or **Arrivals**, and hit "Search"; then a list of flights will be shown. Please note that the permitted range for flights returned is **from yesterday until 5 days in the future** in 4 hours ranges.

# Test iii: A user views details of a particular domain object listed in the search results

## Test Example

   **alice** views the details of the status of a particular flight.

Steps:

   As you already have a list of flights on **Test ii**, you can select a flight by clicking on **More Info** button, and you'll be redirected to the detailed information page for the status of a particular flight.
Data from API: Detailed Flight Status Information
Data from local database: A list of Passengers who booked this flight

# Test iv: A user views all domain objects related to the user

## Test Example

   **alice** views all her bookings. (It's suggested that **Test vi** involving flight booking should be tested first, because if you haven't booked any flight, the page will display "We don't have any booking record for you.")

Steps:

   Log in as **alice**, and you can click on either "Find Your Trips" in the top navigation bar, or "View your bookings" button located in the bottom of the profile page of **alice**.

# Test v: A user views all other users related to the user.

## Test Example

   **bob** views the manifest and a list of crew members of a particular flight he will serve. (It's suggested that **Test vii** involving schedule creating should be tested first, because if you have no schedule arranged first, the page will display "We don't have any schedule record for you.")

Steps:
1. Log in as **bob**, and you can click on either "View Your Schedules" in the top navigation bar, or "View your schedules" button located in the bottom of the profile page of **bob**.
2. Click on "Details" button of a schedule, and you'll see the the manifest and a list of crew members.

# Test vi: A user related to a domain object

## Test Example

   **alice** books a flight.

Steps:
1. Log in as **alice**, click on "Plan Your Trips" in the navigation bar, and you'll be redirected to the "Book your flights" page (#!/booking/new).
2. Enter valid airport codes for both **Origin** (e.g. FRA, standing for Frankfurt Airport) and **Destination** (e.g. LAX, standing for Los Angeles International Airport), select a valid **Date** of departure. Please note that schedules are available **for today and up to 360 days in the future**, and hit "Find Flights".
3. Select a flight you like and hit "Book Now" to finish booking.
4. Finally you'll be redirected to the booking list(#!/booking).

# Test vii: A domain object related to another domain object
## Test Example

   **admin** adds a schedule for a flight (**bob** as the crew).

Steps:
1. Log in as **admin**, and there're three ways to get to "Administration Page" (#!/admin): 1) click on "Administration Page" in the top navigation bar; 2) click on "Admin" (not the bolded one, which directs to the profile page of **admin**) in the top right corner; 3) scroll down to the bottom of profile page, and click on "Administration Page" button.
2. Click on "Schedules" in the list to get to Schedule Management Page(#!/admin/schedule).
3. Besides the top list group showing a list of schedules, you'll find two other list groups for looking up the available crew and the available flights respectively. Select a crew member and a flight, their information will be loaded on the top list group.
4. Click **PLUS** to add this schedule.

# Test viii: An admin creates a user

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Users" (#!/admin/user).
2. At lease enter a username, and click on **PLUS** to create a user. The default role of user is **PASSENGER**.

# Test ix: An admin lists all users

Steps:

Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Users" (#!/admin/user).

# Test x: An admin edits/updates a particular user

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Users" (#!/admin/user).
2. Select user either by typing the username of a user you want to update, then clicking on **SEARCH** icon (magnifying-glass-like) to retrieve the information from database, or by simply clicking on **PENCIL** icon.
3. Do some modifications and clicking on **OK** icon.

# Test xi: An admin removes a user

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Users" (#!/admin/user).
2. Simply click on **remove** icon.

# Test xii: An admin CRUD bookings

## Create a booking

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Bookings" (#!/admin/booking).
2. Type a username (e.g. **alice**), (optional to select food and lounge) and then click on **PLUS** icon and you'll be redirected to "Book flights for **alice**" Page (the same UI with "Book your flights" Page).
3. Repeat Steps 2-3 on **Test vi**.
4. Finally you'll be redirected to "Manage Bookings" page (#!/admin/booking).

## Read a list of bookings

Steps:

Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Bookings" (#!/admin/booking).

## Update a booking

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Bookings" (#!/admin/booking).
2. Select a booking by clicking on **PENCIL** icon. When you select a booking, the editing function of the username is disabled because it's not acceptable to change the passenger in an existing booking.
3. Do some modifications and clicking on **OK** icon.

## Delete a booking

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Bookings" (#!/admin/booking).
2. Simply click on **remove** icon.

# Test xiii: An admin CRUD schedules

## Create a schedule

Already explained on **Test vii**.

## Read a list of schedules

Steps:

Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Schedules" (#!/admin/schedule).

## Update a schedule

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Schedules" (#!/admin/schedule).
2. Select a schedule by clicking on **PENCIL** icon.
3. Do some modifications by selecting another crew member or flight and clicking on **OK** icon.

## Delete a schedule

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Schedules" (#!/admin/schedule).
2. Simply click on **remove** icon.

# Test xiv: An admin CRUD flights with API

## Create a flight

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Flights" (#!/admin/flight).
2. Enter valid airport codes for both **Origin** (e.g. FRA, standing for Frankfurt Airport) and **Destination** (e.g. PVG, standing for Shanghai Pudong International Airport), select a valid **Date** of departure. Please note that schedules are available **for today and up to 360 days in the future**, hit **PLUS** icon, and then a list of available flights will show up.
3. Select a flight by clicking on **Add** button. The flight created in this way is initially not associated with any booking or schedule.

## Read a flight

Steps:

Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Flights" (#!/admin/flight).

## Update a flight

Method: Use the latest flight information obtained from API to update.

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Flights" (#!/admin/flight).
2. Select a flight by clicking on **PENCIL** icon.
3. To avoid conflicts with the actual flight information, updating from API is allowed ONLY. After you hit **OK** icon, the controller will use the selected flight number and departure date to make HTTP requests to Lufthansa API for the latest information. There's a **dateUpdated** in the schema of FLIGHT to record the updated date.

## Delete a flight (Not suggested because even a flight is cancelled, its record is still in the database.)

Steps:
1. Logged in as **admin**, go to "Administration Page" (#!/admin) -> "Flights" (#!/admin/flight).
2. Simply click on **remove** icon.