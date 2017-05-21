I decided to use Lufthansa open API to complete my project.

# Lufthansa Open API
Lufthansa Open API offers the following data access:
1. Reference data about Aircrafts, Airlines, Airports, Countries and Cities (not Lufthansa group specific)
1. Offers also contains airport lounge information for Lufthansa Group and seat map details from Lufthansa
1. Operations contains flight status information from Austrian Airlines, Eurowings, Lufthansa and Swiss Airways
1. Operations also contains schedule information for Lufthansa

# Description of Project


# Domain Objects
1. Flight (flight number)
1. Airport
1. Airlines
1. Lounges
1. Aircraft

## Relation with Other Objects
1. Each flight has one origin and one destination airport (stopover is not accounted as a origin or destination); each flight can be operated by more than one aircrafts.
1. Each airport has many flights; each airport has many lounges.
1. Each airline has many origins and destinations (airports); each airline has many flights.
1. Each lounge belongs to only one airport; each lounge can belong to many airlines.
1. Each aircraft can land in or take off from many airports; each aircraft belongs to only one airline.

# Human Users
1. General Passenger (GP, a general frequent flyer of Lufthansa);
1. Elite Passenger (EP, a frequent flyer member of Lufthansa with a status of Senator or above);
1. Website Administrator (WA).

## Goals the users can accomplish
1. A GP can book flights, search flight schedules, track flight statuses;
1. A EP can accomplish all a GP can do and can order inflight meals, and request for other special services;
1. A WA can create / read / update / delete passengers, flights, airports, airlines, lounges, aircrafts.

## Relations with other users
1. A GP can send messages to / read profile of / follow other passengers including EP and website administrator;
1. A EP can send messages to / read profile of / follow other passengers including GP and website administrator;
1. A WA can send messages to / create / read / update / delete passengers.

## Relations with domain objects
1. A GP can book many flights, and travel to many places (airports);
1. A EP can also book many flights, and travel to many places (airports);
1. A WA can create / read / update / delete many flights or passengers.