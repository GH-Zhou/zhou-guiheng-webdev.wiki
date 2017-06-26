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

   As you already have a list of flights in **Test ii**, you can select a flight by clicking on **More Info** button, and you'll be redirected to the detailed information page for the status of a particular flight.

# Test iv: A user views all domain objects related to the user

## Test Example

   **alice** views all her bookings. (It's suggested that **Test vi** involving flight booking should be tested first, because if you haven't booked any flight, the page will display "We don't have any booking record for you.")

Steps:

   Log in as **alice**, and you can click on either "Find Your Trips" in the top navigation bar, or "View your bookings" button located in the bottom of the profile page of **alice**.

# Test v: A user views all other users related to the user.

## Test Example

   **bob** views the manifest and a list of crew members of a particular flight he will serve. (It's suggested that **Test vii** involving schedule creating should be tested first, because if you have no schedule arranged first, the page will display "We don't have any schedule record for you.")

Steps:

   Log in as **bob**, and you can click on either "View Your Schedules" in the top navigation bar, or "View your schedules" button located in the bottom of the profile page of **bob**.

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
1. Log in as **admin**, and there're three ways to get to Administration Page: 1) click on "Administration Page" in the top navigation bar; 2) click on "Admin" (not the bolded one, which directs to the profile page of **admin**) in the top right corner; 3) scroll down to the bottom of profile page, and click on "Administration Page" button.

# Test viii: An admin creates a user

## Test Example

   **admin** creates a user.

Steps:

# Test ix: An admin lists all users

## Test Example

   **admin** creates a user.

Steps:

# Test x: An admin edits/updates a particular user

## Test Example

   **admin** creates a user.

Steps:

# Test xi: An admin removes a user

## Test Example

   **admin** creates a user.

Steps: