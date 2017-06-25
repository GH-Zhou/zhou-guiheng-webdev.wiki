# Class Diagram
![](https://raw.githubusercontent.com/GH-Zhou/zhou-guiheng-webdev/master/public/project/images/Class%20Diagram%20for%20the%20Project.png)

# Description of Design
## Users
**Passenger**: 14 attributes, 11 methods (covering the functions of booking flights, managing bookings, viewing the passengers on the same flight. sending messages and editing messages)

**Crew**: 14 attributes, 9 methods (covering the functions of viewing the manifest and crew member lists, sending messages and editing messages)

**Admin**: 13 attributes, 19 methods (covering the functions of CRUD passengers, crews, flights, bookings, and schedules)

## Domain Objects
**Flight**: 24 attributes, 12 methods (covering the functions of interacting with the Lufthansa API, and CRUD flights in local database)

**Booking**: 7 attributes, 8 methods (covering the functions of CRUD bookings)

**Schedules**: 7 attributes, 8 methods (covering the functions of CRUD schedules)

**Message**: 5 attributes, 5 methods (covering the functions of messaging)