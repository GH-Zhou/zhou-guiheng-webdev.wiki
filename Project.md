I decided to use [Lufthansa Open API](https://developer.lufthansa.com) to complete my project.
_**(NOTE: When you try to fetch the data from this API, there's possibility that the API will give a response of 5xx SERVER ERROR due to the malfunction of Lufthansa API server (this seldom occurs but I still need to clarify it.). If you do, please contact me and I'll inform Lufthansa developer center and they shall fix it asap.)**_

# Introduction to Lufthansa Open API
Lufthansa Open API offers the following data access:
1. Reference data about Aircrafts, Airlines, Airports, Countries and Cities (not Lufthansa group specific);
1. Offers also contains airport lounge information for Lufthansa Group and seat map details from Lufthansa;
1. Operations contains flight status information from Austrian Airlines, Eurowings, Lufthansa and Swiss Airways;
1. Operations also contains schedule information for Lufthansa.

# Description of Project
As I'm harnessing the API of an airline, the project will present several functions that an airline should have, such as booking / managing flights, or tracking the statuses of flights. An airline will also offer its flight schedules for passengers booking, and the fares (the real fare data requires partnership; thus in this project, the fare data are generated in proportion to the total time of traveling.) The airline functions can be categorized on the users: for a passenger, as mentioned, he/she can plan, retrieve, and track his/her trip; for a crew member, he/she can check the manifest and view the list of crew on certain flights. But the project is not a duplicate of the official website of Lufthansa. What I’m trying to do is to build a more social website. Also, that’s where the current problem of an airline website lies.

Passengers, who have registered as the frequent flyer members, although offered plenty of information and preflight managements already, are still circumscribed in the point of himself/herself. Namely, in most of the airline websites, there’s no connections among these passengers. It would be boring if the website contains the functions for only one user. Therefore, the project is designed to build connections among passengers. They can send messages to the targeted passenger, can know who are taking the same flights with them. For a more complicated system, a social network inside Lufthansa can also be established by connecting the passengers with their favorite social sites like Facebook, Twitter, et cetera. Then, traveling by air becomes a chance to expand your personal connections.

# Domain Objects
1. Flight
1. Booking
1. Schedule
1. Message

## Relations with other objects
1. Each flight has many bookings (for passengers) and schedules (for crew);
1. Each booking has only one flight and is usually accompanied by one or more schedules;
1. Each schedule has only one flight and is usually accompanied by one or more schedules;
1. Each message is usually accompanied by one or more messages.

# Human Users
1. Passenger (PAX);
1. Cabin Crew Member (CC);
1. Administrator (Admin);
1. Anonymous User (AU).

## Goals the users can accomplish
1. A PAX can search flight schedules, book flights, find bookings, track flight statuses, and chat with other users, delete users;
1. A CC can track flight statuses, view the manifest of a flight, know who are making up the cabin crew, and learn about the special requests from passengers (like food or lounge);
1. An Admin can Create/Read/Update/Delete all the domain objects except private messages. But please be careful when CRUD on flights;
1. An AU can only track flight statuses either by airport or flight number.

## Relations with other users
1. A PAX can send messages to / read public profiles of other users including CC and Admin, and can know other users by visiting the flight status page;
1. A CC can send messages to / read public profiles of other users including PAX and Admin;
1. An Admin can send messages to / read public profiles of other users including PAX and CC;
1. An AU cannot connect or be connected with any other user.

## Relations with domain objects
1. A PAX can book many flights, and send many messages;
1. A CC can serve in many flights, and send many messages;
1. An admin can CRUD all the domain objects except private messages;
1. An AU can only track flight statuses.