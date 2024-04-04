**Each heading when prefixed with `api/` and added after the website hostname will make a request to that API**  

[Basic GET and POST info](https://www.w3schools.com/tags/ref_httpmethods.asp)

# GET Requests
## Users
Returns user data for all users

### Users/[id]
Returns the user data for the specific `user_id`

### Users/[id]/following
Returns the users that the user with id of [id] is following

### Users/[id]/followers
Returns the users that follow the user with id of [id]

### Users/follow?from=[id]&to=[id]
Makes a follow from a user with [id] to another user with a different [id]
Responds with 202 when it it successful and 400 if there is an error

### Users/unfollow?from=[id]&to=[id]
Same as follow

## Routes
Returns route data for every route

### Routes/[id]
Returns data for the route with the corresponding `route_id`
***
# Post Requests
## Users
Creates a user using a username and password  
Paremeters are:  
* `username`
* `password`  
Returns are 400 Bad Request with the message "User already exists with that name" when that occurs.

## Routes
Add route data to a specified route  
Parameters are:  
* `route_id` The id of the route you want to add data too
* `data` The data you want to add currently only supports one coordinate location in the form of  
`{"coords": {"speed": 0.0, "heading": 309.7424621582031, "accuracy": 13.604999542236328, "altitude": 65.5999984741211, "latitude": 32.5285029, "longitude": -92.642802, "altitudeAccuracy": 0.938557267189026}, "timestamp": 1708971214042}`