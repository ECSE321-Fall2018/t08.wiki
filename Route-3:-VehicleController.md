# **VehicleController**

## `POST` createVehicle
* http mapping: `/api/vehicle/createvehicle`
* Returns
  * success: "{model} created!"
  * fail: "Vehicle could not be created. Please verify credentials."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|driveruser   |String |driver's username|
|driverpass   |String |driver's password|
|nbOfSeats|int |number of seats in the vehicle|
|colour   |String    |vehicle's colour|
|model     |String |vehicle's model|
|vehicleType|String |type of vehicle|

## `GET` getVehicle
* http mapping: `/api/vehicles/{id}`
* Returns
  * ID's corresponding vehicle

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id  |int |vehicle's ID|

## `POST` findVehicleForDriver
* http mapping: `/api/vehicle/finddriver`
* Returns
  * list of vehicles

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|driveid   |int |driver's ID|