# Class Diagram
![](https://raw.githubusercontent.com/GH-Zhou/zhou-guiheng-webdev/master/public/project/Class%20Diagram%20for%20the%20Project%20of%20CS5610%20Webdev.png)

# Description of Design
1. Special users (administrator and anonymous user) are not included in the class diagram. Administrator can Create/Read/Update/Delete all the instances of the classes in the diagram. Anonymous user can only view the homepage.

2. Users: General Passenger (GP) has at least four attributes (Name, ID, DateOfBirth, and Mileage), and at least three methods (bookFlight, searchFlight, and askService). Elite Passenger (EP) can do all that GP can do (by inheriting from GP) and are granted two extra methods (orderLounge, orderFoods). Cabin Crew (CC) has at least three attributes (Name, ID, Airlines), and has at least three methods (findCrewMember, showManifest, serve). CC can serve the GP/EP, GP/EP can also ask CC for service.

3. Domain Objects: Flight serves as the main object, has at least 10 attributes and 3 methods. It can be directly associated with GP/EP, CC, airport, and aircraft. Other domain objects are expanded from Flight.