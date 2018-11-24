# **ATripController**

## `POST` createTrip
* User story:
  * As a driver, I would like to create a trip so that passengers can see my trip.
* HTTP mapping: `/api/trip/create`
* Returns
  * Success: "Trip created starting at {startLocation}!" (200 Status Code)
  * Failure: "Unable to create trip." 

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|status         |Integer |trip status|
|cost         |String |cost of trip|
|startDate   |Long |UNIX Time Stamp|
|endDate   |Long |UNIX Time Stamp|
|startLocation|String |trip start location|
|stops        |String |stops in the trip|
|vehicleid    |int    |vehicle's ID number|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|

  * Note: Status 0 for ongoing, status 1 for planned, status 2 for completed.
  * Note: Times are implemented as UNIX Time Stamp (in seconds).

## `POST` modifyTrip
* User story:
  * As a driver, I would like to modify a trip so that passengers can see updates.
* HTTP mapping: `/api/trip/modify`
* Returns
  * Success: Modified ATrip object (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid       |int |trip id|
|cost         |String |cost of trip|
|startDate   |Long |UNIX Time Stamp|
|endDate   |Long |UNIX Time Stamp|
|startLocation|String |trip start location|
|stops        |String |stops in the trip|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|

  * Note: Times are implemented as UNIX Time Stamp (in seconds).

## `POST` getUnfilteredTripsList
* User story:
  * As an administrator, I would like to get a list of every trip so that I can manage them. 
* HTTP mapping: `/api/trip/utripslist`
* Returns
  * Success: list of ATrip objects (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |administrator's username|
|password   |String |administrator's password|

## `GET` getTrip
* User story:
  * As a user, I would like to get a trip based on its ID to be able to obtain information.
* HTTP mapping: `/api/trip/trips/{id}`
* Returns
  * Success: ATrip object (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id   |int |ID's corresponding trip|

## `POST` selectTrip
* User story:
  * As a passenger, I would like to choose a trip to be able to join a trip.
* HTTP mapping: `/api/trip/select`
* Returns
  * Success: "Passenger {username} selected this trip." (200 Status Code)
  * Failure: Error message

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|ATripID    |int |trip's ID|
|username   |String |passenger's username|
|password   |String |passenger's password|

## `POST` cancelTrip
* User story:
  * As a passenger or driver, I would like to cancel a trip I've selected so I can have more freedom in my choices. 
* HTTP mapping: `/api/trip/cancel`
* Returns
  * Success: "" (200 Status Code)
  * Failure: Error message

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|ATripID    |int |trip's ID|
|username   |String |username|
|password   |String |password|

## `POST` changeTripStatus
* User story:
  * As a driver, I would like to change my trip's status so that the system knows what the status is.
  * Trip Status: 0 - Ongoing, 1 - Planned, 2 - Completed
* HTTP mapping: `/api/trip/status`
* Returns
  * Success: "" (200 Status Code)
  * Failure: Error message

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|
|username   |String |driver's username|
|password   |String |driver's password|
|tripstatus   |int |tripstatus|

## `POST` passengerOnTrip
* User story:
  * As an administrator, I would like to see all the passengers on a certain trip.
* HTTP mapping: `/api/trip/passengers`
* Returns
  * Success: List of passenger user IDs (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` driverOnTrip
* User story:
  * As a user, I would like to see the driver on a certain trip.
* HTTP mapping: `/api/trip/driver`
* Returns
  * Success: Driver's user ID (200 Status Code)
  * Failure: -1

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` usertrip
* User story:
  * As a user, I would like to see all the trips associated with my account so that I can manage these trips.
* HTTP mapping: `/api/trip/usertrips`
* Returns
  * Success: List of Trip Ids (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | username|
|password   |String |password|

## `POST` usertripstatus
* Administrator story:
  * As an administrator, I would like to see the trip that a user has added with a certain trip status.
* HTTP mapping: `/api/trip/usertripstatus`
* Returns
  * Success: Array of JSON Objects - includes following fields (200 Status Code)
    * userid (User's ID)
    * username (User username)
    * userrole (User role - Driver or Passenger)
    * startlocation (Start location of trip)
    * stops (Stops of trip currently on)
    * tripid (ID of trip that user added)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | Admin username|
|password   |String |Admin password|
|status   |Integer |Trip status|
|role   |String |User role (Driver or Passenger)|

  * Note: Status 0 for ongoing, status 1 for planned, status 2 for completed.

## `POST` findtripstatus
* Administrator story:
  * As an administrator, I would like to see all of the trips that have a certain status.
* HTTP mapping: `/api/trip/findtripstatus`
* Returns
  * Success: Array of JSON Objects - ATrip (see ATrip entity) (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | Admin username|
|password   |String |Admin password|
|status   |Integer |Trip status|

  * Note: Status 0 for ongoing, status 1 for planned, status 2 for completed.

## `POST` ranking
Administrator story:
  * As an administrator, I would like to see the ranking of users based on the number of trips completed.
* HTTP mapping: `/api/trip/ranking`
* Returns
  * Success: Array of JSON Objects - includes following fields (200 Status Code)
    * userid (User's ID)
    * username (User username)
    * userrole (User role - Driver or Passenger)
    * tripnumber (Number of trips user has been on in time period)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | Admin username|
|password   |String |Admin password|
|startdate   |Long |UNIX Time Stamp|
|enddate   |Long |UNIX Time Stamp|
|role   |String |User role (Driver or Passenger)|

  * Note: Times are implemented as UNIX Time Stamp, to get overall ranking, use a small number for startdate (0) and a large one for enddate (above 3 billion).

## `POST` popularroute
* Administrator story:
  * As an administrator, I would like to see the most popular trips from start location to a single stop.
* HTTP mapping: `/api/trip/popularroute`
* Returns
  * Success: Array of Strings format <start-to-stop>;<number-of-trips-with-start-and-stop-similar> (200 Status Code)
    * i.e. Montreal - Toronto;4 
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String | Admin username|
|password   |String |Admin password|
|startdate   |Long |UNIX Time Stamp|
|enddate   |Long |UNIX Time Stamp|

  * Note: Times are implemented as UNIX Time Stamp, to get overall ranking, use a small number for startdate (0) and a large one for enddate (above 3 billion).

## `POST` findTrip
* User story:
  * As a user, I would like to find a trip so that I can take it.
* HTTP mapping: `/api/trip/find`
* Returns
  * Success: List of Trip IDs (200 Status Code)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|startloc    |String|trip's start location|
|stop   |String |stops in the trip|
|startdate   |Integer |trip's start date|
|enddate   |Integer |trip's end location|
|vehtype   |String |type of vehicle used on trip|
|max cost   |Double|maximum cost of trip|