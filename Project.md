I decided to use [Lufthansa Open API](https://developer.lufthansa.com) to complete my project.

# Introduction to Lufthansa Open API
Lufthansa Open API offers the following data access:
1. Reference data about Aircrafts, Airlines, Airports, Countries and Cities (not Lufthansa group specific)
1. Offers also contains airport lounge information for Lufthansa Group and seat map details from Lufthansa
1. Operations contains flight status information from Austrian Airlines, Eurowings, Lufthansa and Swiss Airways
1. Operations also contains schedule information for Lufthansa

# Description of Project
As I'm harnessing the API of an airline, the project will present several functions that an airline should have, such as booking / managing flights, tracking the statuses of flights, or searching for the airport / destination / lounge information provided by the airline. An airline will also own its aircrafts, flight schedules, and available seats (displayed in seatmap) as well as the fares (the real fare data requires partnership; thus in this project, the fare data are randomly generated.) The airline services can be categorized based on the grade of a frequent flyer: a general passenger can access transaction page of flights but cannot order the inflight meals which is for elite passenger; moreover, an elite passenger is offered more special services like discounted business class. But the project is not a duplicate of the official website of Lufthansa. What I’m trying to do is to build a more social website. Also, that’s where the current problem of an airline website lies.

Passengers, who have registered as the frequent flyer members, although offered plenty of information and preflight managements already, are still circumscribed in the point of himself/herself. Namely, in most of the airline websites, there’s no connections among these passengers. It would be boring if the website contains the functions for only one user. Therefore, the project is designed to build connections among passengers. They can send messages to the targeted passenger, can follow other passengers, can know who are taking the same flights with them, and can even learn about the persons sitting beside you in advance by looking through their social page. A mini social network inside Lufthansa can also be established by connecting the passengers with their favorite social sites like Facebook, Twitter, et cetera. Then, traveling by air becomes a chance to expand your personal connections.

# Domain Objects
1. Flight (flight number)
1. Airport
1. Airlines
1. Lounges
1. Aircraft

## Relation with other objects
1. Each flight has one origin and one destination airport (stopover is not accounted as a origin or destination); each flight can be operated by more than one aircrafts.
1. Each airport has many flights; each airport has many lounges.
1. Each airline has many origins and destinations (airports); each airline has many flights.
1. Each lounge belongs to only one airport; each lounge can belong to many airlines.
1. Each aircraft can land in or take off from many airports; each aircraft belongs to only one airline.

# Human Users
1. General Passenger (GP, a general frequent flyer of Lufthansa);
1. Elite Passenger (EP, a frequent flyer member of Lufthansa with a status of Senator or above);
1. A Cabin Crew Member (CC).

## Goals the users can accomplish
1. A GP can book flights, search flight schedules, track flight statuses;
1. A EP can accomplish all a GP can do and can order inflight meals, and request for other special services;
1. A CC can view the manifest of a flight, know who else are making up the cabin crew, and learn about the special requests from passengers.

## Relations with other users
1. A GP can send messages to / read profile of / follow other passengers including EP, and receive services from many CCs;
1. A EP can send messages to / read profile of / follow other passengers including GP, and receive services from many CCs;
1. A CC can read profile of / offer services to passengers, and can know other CCs.

## Relations with domain objects
1. A GP can book many flights, and travel to many places (airports);
1. A EP can also book many flights, and travel to many places (airports);
1. A CC can serve many passengers, and travel in many flights.