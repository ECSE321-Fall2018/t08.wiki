# **VehicleController**

## `POST` createVehicle
* User story:
  * As a driver, I would like to give passengers details about my vehicle to ensure they can recognize the correct vehicle.
* http mapping: `/api/vehicle/create`
* Returns
  * success: "{model} created!" (status code 200)
  * Failure: "Vehicle could not be created. Driver may already have vehicle."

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
  * As a user, I would like to be able to find a vehicle from its ID so I can manage things if needed. 
* http mapping: `/api/vehicle/vehicles/{id}`
* Returns
  * Success: Vehicle object (status code 200)
  * Failure: null

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id  |int |vehicle's ID|

## `POST` findVehicleForDriver
* User story:
  * As a driver, I would like to see my vehicles to be able to manage things if needs be.
* http mapping: `/api/vehicle/finddriver`
* Returns
  * Success: Vehicle ID (200 status code)
  * Failure: -1

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|driverusername   |String |driver username|
|driverpassword   |String |driver password|