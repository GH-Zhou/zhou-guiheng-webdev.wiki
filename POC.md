I implemented the Flight Information Page, an instance of a list of domain objects (flights), and the Flight Status Page, an instance of a particular domain object.

# Flights departing from a certain airport (Flight Information Page)

![](https://raw.githubusercontent.com/GH-Zhou/zhou-guiheng-webdev/master/public/project/images/Flight%20Info%20Page.png)

[https://webdev-summer-1-2017.herokuapp.com/project/index.html#!/operations/flightstatus/departures/FRA/2017-06-29/09:00](https://webdev-summer-1-2017.herokuapp.com/project/index.html#!/operations/flightstatus/departures/FRA/2017-06-29/09:00)

According to Lufthansa API, you can only retrieve the status of all flights departing from a specific airport within a given time range. The permitted range is **from yesterday until 5 days in the future**. At most 80 flights will be returned. Suggested Time ranges from 06:00 to 21:00.

After clicking on "Search", a list of flights are shown.
![](https://raw.githubusercontent.com/GH-Zhou/zhou-guiheng-webdev/master/public/project/images/Flight%20Info%20Page%20-2.png)

And you can click "More Info" at the end of each line for more concrete information of this flight, and you'll be directed to Flight Status page.

# Flight status for a particular flight (Flight Status Page)
![](https://raw.githubusercontent.com/GH-Zhou/zhou-guiheng-webdev/master/public/project/images/Flight%20Status%20Response%20Page.png)