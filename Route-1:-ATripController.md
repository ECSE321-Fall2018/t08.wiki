# **ATripController**

## `POST` createTrip
* User story:
  * As a driver, I would like to create a trip so that passengers can see my trip.
* http mapping: `/api/trip/createtrip`
* Returns
  * success: "Trip created starting at {startLocation} !"
  * fail: "Unable to create trip."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|status       |int    |active or inactive user |
|cost         |String |cost of trip|
|startDate    |int    |trip beginning date|
|endDate      |int    |trip ending date|
|startLocation|String |trip start location|
|stops        |String |stops in the trip|
|vehicleid    |int    |vehicle's ID number|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|

## `POST` getUnfilteredTripsList
* User story:
  * As an administrator, I would like to get a list of every trip so that I can manage them. 
* http mapping: `/api/trip/utripslist`
* Returns
  * list of users OR
  * list of trips

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |administrator's username|
|password   |String |administrator's password|

## `GET` getTrip
* User story:
  * As a user, I would like to get a trip based on its ID to be able to obtain information.
* http mapping: `/api/trip/trips/{id}`
* Returns
  * ATrip object

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id   |int |ID's corresponding trip|

## `POST` selectTrip
* User story:
  * As a passenger, I would like to choose a trip to be able to be on said trip. 
* http mapping: `/api/trip/selectTrip`
* Returns
  * "Passenger {username} selected this trip."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|ATripID    |int |trip's ID|
|username   |String |passenger's username|
|password   |String |passenger's password|

## `POST` cancelTrip
* User story:
  * As a passenger, I would like to cancel a trip I've selected so I can have more freedom in my choices. 
* http mapping: `/api/trip/cancelTrip`
* Returns
  * "User or trip does not exist." OR
  * "Unable to authenticate user to cancel trip." OR
  * "Trip " {aTripID} "deleted"

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|ATripID    |int |trip's ID|
|username   |String |passenger's username|
|password   |String |passenger's password|

## `POST` changeTripStatus
* User story:
  * As a driver, I would like to change my trip's status so that the system knows what the status is.
  * Trip Status: 0 - Ongoing, 1 - Planned, 2 - Completed
* http mapping: `/api/trip/status`
* Returns
  * "User or trip does not exist." OR
  * "Unable to authenticate user to change trip status." OR
  * "Only a driver can change the status of a trip." OR
  * "Driver can only change status of their own trip." OR
  * "Trip status changed successfully."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|
|username   |String |driver's username|
|password   |String |driver's password|
|tripstatus   |int |tripstatus|

## `POST` passengerOnTrip
* User story:
  * As an administrator, I would like to see on which trip a particular passenger is on so I can manage things if needed. 
* http mapping: `/api/trip/passengerontrip
* Returns
  * passenger's ID

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` driverOnTrip
* User story:
  * As a user, I would like to see on which trip a particular driver is in charge of so I can manage things if needed. 
* http mapping: `/api/trip/driverontrip
* Returns
  * driver's ID

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` usertrip
User story:
  * As a user, I would like to see all the trips associated with my account so that I can manage these trips.
* http mapping: `/api/trip/usertrip
* Returns
  * List of Trip Ids

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | username|
|password   |String |password|

## `POST` findTrip
* User story:
  * As a user, I would like to find a trip so that I can take it.
* http mapping: `/api/trip/find`
* Returns
  * a list of trip IDs

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|startloc    |String|trip's start location|
|stop   |String |stops in the trip|
|startdate   |Integer |trip's start date|
|enddate   |Integer |trip's end location|
|vehtype   |String |type of vehicle used on trip|
|max cost   |Double|maximum cost of trip|