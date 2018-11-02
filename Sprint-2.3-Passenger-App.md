**Note:** If you see error `"Failure: Attempt to invoke method 'int org.json.JSONObject.getInt(java.lang.String)' on a null object reference"`, the Android app is unable to communicate with the backend database.

**Solution:** It may be possible that our Heroku server is down, which shuts off after a certain period of inactivity. If this happens, run this command in the terminal `curl -X GET https://rideshare08.herokuapp.com/api/trip/trips/8` to "wake" the server up.

# Login/Register Page
When you run the app, you will be greeted by a login page:

<img src="https://user-images.githubusercontent.com/20577302/47898097-cc387b80-de4a-11e8-9d51-91f715d8b13a.png" height="500" />

If this is your first time here, you will probably want to register for an account. To do that, click the "Register" button to get to the register page:

<img src="https://user-images.githubusercontent.com/20577302/47898098-ce023f00-de4a-11e8-9016-75b9b0e4dcc1.png" height="500" />

After you have registered, you may login to the app.
Note: You cannot use your passenger's account to login into the driver app.

# Main Screen
Pretty self explanatory:

<img src="https://user-images.githubusercontent.com/20577302/47898100-cfcc0280-de4a-11e8-9217-eb19ec6149b8.png" height="500" />

If you click on "My Trips", you'll notice that it leads to a blank page. This is because as a passenger, you have not selected any trips yet.

# Select Trip
To select a trip, go to the main screen menu and click "Find Trip" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898102-d195c600-de4a-11e8-8eca-42dbd53bd5c6.png" height="500" />

You'll have access to a variety of optional filters. To avoid them, you can simply press "Select Trip" without touching any of the text fields. This will retrieve a list of trips, which you can click to see more detail and add a trip:

<img src="https://user-images.githubusercontent.com/20577302/47898104-d35f8980-de4a-11e8-8a4d-aea08f2a2012.png" height="500" />

<img src="https://user-images.githubusercontent.com/20577302/47898107-d5294d00-de4a-11e8-9366-7b6175353658.png" height="500" />

# My Trip
Now that you have selected at least one trip, you can view your trips now. Go to the main screen menu and click "My Trips" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898108-d78ba700-de4a-11e8-836c-fc6e2272dba6.png" height="500" />

The left column is the trip ID, while the right column contains the starting location and stops.
If you click on one of the trips, you get access to more info about the trip:

<img src="https://user-images.githubusercontent.com/20577302/47898113-d8bcd400-de4a-11e8-86c8-49059dcaab2c.png" height="500" />

You can even press the X button to unselect a trip.
There is also a back button at the top left corner to go back.

# Update User
If you need to update your email, name, or password, go to the main menu screen and press "Update User" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898115-db1f2e00-de4a-11e8-9e04-2ba740d16c8c.png" height="500" />

In the example above, the user is changing username and password.