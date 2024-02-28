**Each heading when prefixed with `api/` and added after the website hostname will make a request to that API**  

Colors meaning:  
![#06d100](https://placehold.co/15x15/61d100/61d100.png) GET  
![#cad100](https://placehold.co/15x15/cad100/cad100.png) POST  
[Basic GET and POST info](https://www.w3schools.com/tags/ref_httpmethods.asp)

***

## ![#06d100](https://placehold.co/15x15/61d100/61d100.png) Users
Returns user data for all users

### ![#cad100](https://placehold.co/15x15/cad100/cad100.png) Users
Creates a user using a username and password  
Paremeters are:  
* `username`
* `password`

### ![#06d100](https://placehold.co/15x15/61d100/61d100.png) Users/[id]
Returns the user data for the specific `user_id`

## ![#06d100](https://placehold.co/15x15/61d100/61d100.png) Routes
Returns route data for every route

### ![#cad100](https://placehold.co/15x15/cad100/cad100.png) Routes
Add route data to a specified route  
Parameters are:  
* `route_id` The id of the route you want to add data too
* `data` The data you want to add currently only supports one coordinate location in the form of  
`{"coords": {"speed": 0.0, "heading": 309.7424621582031, "accuracy": 13.604999542236328, "altitude": 65.5999984741211, "latitude": 32.5285029, "longitude": -92.642802, "altitudeAccuracy": 0.938557267189026}, "timestamp": 1708971214042}`

### ![#06d100](https://placehold.co/15x15/61d100/61d100.png) Routes/[id]
Returns data for the route with the corresponding `route_id`