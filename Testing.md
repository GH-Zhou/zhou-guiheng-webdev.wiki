# Users
1. **Anonymous user**.
2. **admin**.
3. **alice**, a passenger.
4. **bob**, a crew member.

# Test i: A user related to another user
## Test Example

**alice** left an message to **admin**, and **admin** replied to that message.

Steps:
1. Log in as **alice** (#!/login), and you'll be redirected to the profile page (#!/profile) of **alice**;
2. Scroll down to the input box labeled as "Chat with", enter **admin**, hit "Go", and you'll reach the chat page (#!/chat_with/admin);
3. Write something like "Hello, admin!" and click **PLUS** button to send;
4. Open a new page in **incognito**, log in as **admin**, enter **alice** and click "Go" to view the message **alice** just send;
5. Write something and click **PLUS** button to reply;
6. In the browser of **alice**, she should see the message from **admin**.
(The current logged-in user can edit his/her own messages by hitting **PENCIL** button and do some modifications, then click **OK** button to update. He/she can also delete his/her own messages.)

# Test ii: A user searches for list of domain objects that match a criteria

## Test Example 1

**alice** searches the flight statuses by airport and a list of flights from this airport is shown.

Steps:

## Test Example 2

**alice** searches the flight schedule for booking.


Steps:

# Test iii: A user views details of a particular domain object listed in the search results
## Test Example

**alice** 

Steps

# Test iv: A user views all domain objects related to the user.

## Test Example

# Test v: A user views all other users related to the user, e.g., a fan sees all their favorite football (soccer) players in their profile page, a social network user sees all other users they are following and sees users that are following them, etc.
# Test vi: A user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product
# Test vii: A domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredients, etc.
# Test viii: An admin creates a user
# Test ix: An admin lists all users
# Test x: An admin edits/updates a particular user
# Test xi: An admin removes a user
