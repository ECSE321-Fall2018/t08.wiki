**Note:** If you see error `"Failure: Attempt to invoke method 'int org.json.JSONObject.getInt(java.lang.String)' on a null object reference"`, the Android app is unable to communicate with the backend database.

**Solution:** It may be possible that our Heroku server is down, which shuts off after a certain period of inactivity. If this happens, run this command in the terminal `curl -X GET https://rideshare08.herokuapp.com/api/trip/trips/8` to "wake" the server up.

# Login/Register Page
When you run the app, you will be greeted by a login page:

<img src="https://user-images.githubusercontent.com/20577302/47897808-87f8ab80-de49-11e8-9aff-4ae9e6ae993c.png" height="500" />

&nbsp;

If this is your first time here, you will probably want to register for an account. To do that, click the "Register" button to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47897903-fdfd1280-de49-11e8-932e-573c00bdcab0.png" height="500" />

After you have registered, you may login to the app by pressing the "Login" button.  
Note: You cannot use your driver's account to login into the passenger app.

# Main Screen Menu
After logging in, you'll see the main screen menu, which is pretty self-explanatory:

<img src="https://user-images.githubusercontent.com/20577302/47897926-10774c00-de4a-11e8-8b3d-58ef33de55e1.png" height="500" />

If you click on "My Trips", you'll notice that it leads to a blank page. This is because as a driver, you have not created any trips yet.

# Create Vehicle 
Before you can create a trip, you must specify the details of your vehicle. To do so, click "Update User" from the main screen menu to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47897960-271da300-de4a-11e8-966f-8ee95cf9c3b6.png" height="500" />

# Create Trip
After that, you are now able to create a trip. In the main screen menu, click "Create Trip" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898045-8a0f3a00-de4a-11e8-98f1-673eeaccfcec.png" height="500" />

As you can see from above, the list of details a driver must fill out for a stop is quite extensive:
* starting location (string)
* start date (datepicker selection)
* start time (timerpicker selection)
* at least one stop (string)
* a cost associated with each stop (integer)
* end date (datepicker selection)
* end time (timerpicker selection)

# My Trips
Now that you have created at least one trip, you can view them now. Go to the main screen menu and click "My Trips" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898056-998e8300-de4a-11e8-89a6-1a837e30bb0f.png" height="500" />

The left column is the trip ID, while the right column contains the starting location and stops.
You can even click on a trip to...
* see more details
* change its status
* modify its details
* cancel it

<img src="https://user-images.githubusercontent.com/20577302/47898855-03f4f280-de4e-11e8-8228-ee4a9c25f749.png" height="500"  />

# Update User
If you need to update your email, name, or password, go to the main menu screen and press "Update User" to get to this page:

<img src="https://user-images.githubusercontent.com/20577302/47898077-b1660700-de4a-11e8-8a29-d41865af105b.png" height="500" />

From the above example, the user attempted to just change his email address.