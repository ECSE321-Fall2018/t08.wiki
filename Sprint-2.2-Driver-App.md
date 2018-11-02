**Note:** If you are having connection issues while using the app, it may be possible that our Heroku server is down, which shuts off after a certain period of inactivity. If this happens, run this command in the terminal `curl -X GET https://rideshare08.herokuapp.com/api/trip/trips/8` to "wake" the server up.

# Login Page
When you run the app, you will be greeted by a login page:



If this is your first time here, you will probably want to register for an account. To do that, click the "Register" button:

[img]

After you have registered, you may login to the app by pressing the "Login" button.
Note: You cannot use your driver's account to login into the passenger app.

# Main Screen Menu
After logging in, you'll see the main screen menu, which is pretty self-explanatory:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45030009_364633814080272_103286722153938944_n.png?_nc_cat=110&_nc_ht=scontent-lga3-1.xx&oh=5e9919fe8d60f12b5841b1fb5c65feae&oe=5C7DDC58)

If you click on "My Trips", you'll notice that it leads to a blank page. This is because as a driver, you have not created any trips yet.

# Create Vehicle 
Before you can create a trip, you must specify the details of your vehicle. To do so, click "Update User" from the main screen menu:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45150753_512658585899431_1678362172897361920_n.png?_nc_cat=104&_nc_ht=scontent-lga3-1.xx&oh=c1938b6bebd76d7ce09797f9c81531a0&oe=5C3C55E1)

# Create Trip
After that, you are now able to create a trip. In the main screen menu, click "Create Trip":

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45150386_1145066055618411_357005159181582336_n.png?_nc_cat=108&_nc_ht=scontent-lga3-1.xx&oh=2dbe6fc5d1a33cf532e4ec92d982d2ab&oe=5C7B6F9F)

As you can see from above, the list of details a driver must fill out for a stop is quite extensive:
* starting location (string)
* start date (selection)
* start time (selection)
* at least one stop (string)
* a cost associated with each stop (integer)
* end date (selection)
* end time (selection)

# My Trips
Now that you have created at least one trip, you can view them now. Go to the main screen menu and click "My Trips":

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45167886_330422214180229_3830852618893131776_n.png?_nc_cat=107&_nc_ht=scontent-lga3-1.xx&oh=ddce45597d9207b085f2b8707112f5f0&oe=5C7CCA42)

The left column is the trip ID, while the right column contains the starting location and stops.

# Update User
If you need to update your email, name, or password, go to the main menu screen and press "Update User":