In both Android apps, we've made several considerations and created errors and tests for them:
* The driver app can only be logged in by driver accounts
* The passenger app can only be logged in by passenger accounts
* During registration, all fields must be filled in
* The confirmed password must match with the first password
* The password must be at least 8 characters long
* The email address must be valid
* Drivers must "create" a vehicle before creating trips
* When creating a trip, it...
  * cannot end before it begins
  * has to have a start location and at least one stop
  * for stop, you must specify a cost
* Passengers cannot join a trip that they are already in
* When searching for a trip, only trips that have enough space will be presented