Brainstorming for the 2016 Fish Fry Map

to do: 
* [ ] markers based on venue type
* [X] custom pop-ups
* [ ] venue list
* [ ] geolocation 
* [ ] driving directions
* [ ] find nearest (geolocation + driving directions)
* [ ] add "when" filter: regex the "when" data from the description

# The Business Logic of the original Google Map

### shapes

* lunch = star shape
* no lunch = round shape

### colors

* church = blue color
* business = yellow color
* community org = green color
* fire dept = red color

### extras

* pierogies = the shape+color combo from above, plus an extra pierogie symbol


# New search and symbol logic 

Colors and or relevant icons used to indicate just the type of venue. Data just captures church or not a church, though venue type can be found in description. (Maybe parse that out with a keyword search?)

Check boxes to allow users to select which combination of things they want in their Fish Fry:

* [X] Alcohol :beer: 
* [X] Homemade Pierogies :sweet_potato: 
* [X] Open for Lunch :spaghetti: 


# Map Tech Inspiration

* https://github.com/bmcbride/bootleaf
* http://clhenrick.io/using-cartodb-and-datatables/#using-the-cartodb-js-library
* https://github.com/clhenrick/React-Leaflet-demo
* http://gassc.github.io/pcbwmap/