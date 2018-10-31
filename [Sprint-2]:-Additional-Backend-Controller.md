# **ATripController**

## `POST` modifyTrip (added)
* User story:
  * As a driver, I would like to modify the a trip I have created.
* HTTP mapping: `/api/trip/modify`
* Returns
  * success: modified trip
  * fail: unmodified trip

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|cost         |String |cost of trip|
|startDate    |int    |trip beginning date|
|endDate      |int    |trip ending date|
|startLocation|String |trip start location|
|stops        |String |stops in the trip|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|

# **VehicleController**
## `POST` createVehicle (modified)
* User story:
  * As a driver, I would like to give passengers details about my vehicle to ensure they can recognize the correct vehicle.
* HTTP mapping: `/api/vehicle/create`
* Returns
  * success: "{model} created!"
  * fail: "Vehicle could not be created. Please verify credentials."
* Modification:
  *a driver cannot vehicle if there is already a vehicle existing under the driver

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|
|nbOfSeats    |int    |number of seats in the vehicle|
|colour       |String |vehicle's colour|
|model        |String |vehicle's model|
|vehicleType  |String |type of vehicle|