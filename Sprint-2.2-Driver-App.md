**Note:** If you are having connection issues while using the app, it may be possible that our Heroku server is down, which shuts off after a certain period of inactivity. If this happens, run this command in the terminal `curl -X GET https://rideshare08.herokuapp.com/api/trip/trips/8` to "wake" the server up.

# Login Page
When you run the app, you will be greeted by a login page:

[img]

If this is your first time here, you will probably want to register for an account. To do that, click the "Register" button:

[img]

After you have registered, you may login to the app.
Note: You cannot use your driver's account to login into the passenger app.

# Home Screen
Pretty self explanatory:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45030009_364633814080272_103286722153938944_n.png?_nc_cat=110&_nc_ht=scontent-lga3-1.xx&oh=5e9919fe8d60f12b5841b1fb5c65feae&oe=5C7DDC58)

If you click on "My Trips", you'll notice that it leads to a blank page. This is because 

# Create Vehicle 
(if driver did not create their vehicle before creating the trip)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45150753_512658585899431_1678362172897361920_n.png?_nc_cat=104&_nc_ht=scontent-lga3-1.xx&oh=c1938b6bebd76d7ce09797f9c81531a0&oe=5C3C55E1)

* to create vehicle, driver must fill out:
  * vehicle type (string)
  * model (string)
  * color (string)
  * number of seat (integer)

# Main Screen
* Note that stop 1 is the final destination by default

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45150386_1145066055618411_357005159181582336_n.png?_nc_cat=108&_nc_ht=scontent-lga3-1.xx&oh=2dbe6fc5d1a33cf532e4ec92d982d2ab&oe=5C7B6F9F)

* In order to create a trip, driver must fill out:
  * starting location (string)
  * start date (selection)
  * start time (selection)
  * at least one stop (the other two are optional) (string)
    * a cost associated with each stop (integer)
  * end date (selection)
  * end time (selection)

# My Trip
* allows driver to view their trips

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/45167886_330422214180229_3830852618893131776_n.png?_nc_cat=107&_nc_ht=scontent-lga3-1.xx&oh=ddce45597d9207b085f2b8707112f5f0&oe=5C7CCA42)

* contains information about:
  * starting location
  * stops (stop 1 is considered as final destination)