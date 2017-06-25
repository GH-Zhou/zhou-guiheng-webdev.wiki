This page will guide you on how to test the user to user and domain object relations.

# user to user relations (Messaging)
To navigate to chatting page, you can either go to your personal profile first, and then find the label **Chat with**, enter the username you want to talk with, or you can use the link (http://webdev-summer-1-2017.herokuapp.com/project/index.html#!/chat_with/{{username}}).

For instance, when logged in as **alice**, she can contact **admin** by entering her profile, then enter **admin**, and press **Go**. Or use this link (http://webdev-summer-1-2017.herokuapp.com/project/index.html#!/chat_with/admin). **alice** can send as many messages as she can; on the other hand, when logged in as **admin**, after navigating to "/chat_with/alice" page, **admin** can see the messages sent from **alice**, and reply to her.

# user to domain relations (Booking)
Logged in as **alice**, browsing "Book your flights" page (http://webdev-summer-1-2017.herokuapp.com/project/index.html#!/booking/new), **alice** can search flight schedules by entering proper airport codes for both origin and destination (e.g., **FRA** and **JFK**), as well as selecting the departure date in the format "yyyy/MM-/dd" (e.g., **2017/07/05**). According to the documentation of Lufthansa API, schedules of flights are available for today and up to 360 days in the future. 

Then hit "Find Flights", after a second, the available flight list will show up. **alice** can add a trip by clicking "Book Now". When a booking is created, the controller will first look up the flight in the local database; if it's not existing, the controller will call _**createFlight()**_ method in _**flightService**_.