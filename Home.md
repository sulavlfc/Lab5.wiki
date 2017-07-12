We have 2 assignments here :
1. Song Search
2. Map and Weather

* **Song Search**

In this assignment, whenever a user types in a search query top 5 results from **Youtube API** and **FreeSound API** for that query are displayed. The search term is passed on to the Youtube API and and either of VideoID or PlaylistID or ChannelId is searched based on what the response consists. The Ids from top 5 results are appended into a youtube  iframe link as `https://www.youtube.com/embed/responseID`. The result is stored inside an array and using `ng-repeat` displayed in the browser. 

***

Similarly, the query is also passed into **FreeSound API** and using the similar technique as above the results are appened into freesound iframe link as `https://freesound.org/embed/sound/iframe/responseId/simple/medium` where `simple/medium` is nothing but frame size. The results are then pushed inside an array and displayed in the browser using `ng-repeat`. 

* **Map and Weather**

In this assignment, whenever a user types in search query google autocomplete should appear and location should be displayed along with the current temperature. For google autocomplete and maps, i used a `ng-map` directive as i found  to be much better than typical javascript map method. The library i used is [this](https://ngmap.github.io/). Once the user types in, the google autocomplete completes the typed location. The location coordinates are extracted and is sent into **weatherunderground** api to get the current weather condition for that location. The api request made returns a response and required result is extracted and sent to the browser to display. 
***

***

***
