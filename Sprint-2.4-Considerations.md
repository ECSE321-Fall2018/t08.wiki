In both Android apps, we've made several considerations and created errors and tests for them:
* the driver app can only be logged in by driver accounts
* the passenger app can only be logged in by passenger accounts
* during registration, all fields must be filled in
* the confirmed password must match with the first password
* the password must be at least 8 characters long
* the email address must be valid
* drivers must "create" a vehicle before creating trips
* when creating a trip, it...
  * cannot end before it begins
  * has to have a start location and at least one stop
  * for stop, you must specify a cost
* passengers cannot join a trip that they are already in