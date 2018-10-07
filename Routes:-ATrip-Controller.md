# **ATrip Controller**

## `POST` createTrip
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
* http mapping: `/api/trip/utripslist`
* Returns
  * list of users OR
  * list of trips

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |administrator's username|
|password   |String |administrator's password|

## `GET` getTrip
* http mapping: `/api/trip/trips/{id}`
* Returns
  * ID's corresponding trip

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id   |int |ID's corresponding trip|

## `POST` selectTrip
* http mapping: `/api/trip/selectTrip`
* Returns
  * "Passenger {username} selected this trip."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|ATripID    |int |trip's ID|
|username   |String |passenger's username|
|password   |String |passenger's password|

## `POST` cancelTrip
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
|tripstatus   |int ||

## `POST` passengerOnTrip
* http mapping: `/api/trip/passengerontrip
* Returns
  * passenger's ID

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` driverOnTrip
* http mapping: `/api/trip/driverontrip
* Returns
  * driver's ID

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|tripid    |int |trip's ID|

## `POST` usertrip
* http mapping: `/api/trip/usertrip
* Returns
  * ??

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |driver's username|
|password   |String |driver's password|