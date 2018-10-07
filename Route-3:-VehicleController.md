# **VehicleController**

## `POST` createVehicle
* User story:
  * As a driver, I would like to give passengers details about my vehicle to ensure they can recognize the correct vehicle.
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
* User story:
  * As an administrator, I would like to be able to find a vehicle from its ID so I can manage things if needed. 
* http mapping: `/api/vehicles/{id}`
* Returns
  * ID's corresponding vehicle

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id  |int |vehicle's ID|

## `POST` findVehicleForDriver
* User story:
  * As an Driver, I would like to see my vehicles to be able to manage things if needs be.
* http mapping: `/api/vehicle/finddriver`
* Returns
  * list of vehicles

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|driverusername   |String |driver username|
|driverpassword   |String |driver password|