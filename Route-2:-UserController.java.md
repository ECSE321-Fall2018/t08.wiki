# **UserController**

## `POST` createUser
* http mapping: `/api/user/createUser`
* Returns
  * success: "{role} {userName} created."
  * fail: "{role} {userName} could not be created, select a new username and make sure your email has not been used before."

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|status       |boolean    |??? |
|email|String |user's email adress|
|name      |String    |user's name|
|role        |String |passenger, driver, or administrator|
|password   |String |user's password|

## `POST` updateUser
* http mapping: `/api/user/updateUser`
* Returns
  * updated user

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|email|String |user's email adress|
|name      |String    |user's name|
|role        |String |passenger, driver, or administrator|
|password   |String |user's password|

## `POST` authenticateUser
* http mapping: `/api/user/authenticate`
* Returns
  * success: user can log in
  * fail: user cannot log in

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|password   |String |user's password|

## `GET` getUser
* http mapping: `/api/user/users/{id}`
* Returns
  * ID's corresponding user 

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|id   |int |ID's corresponding user|

## `POST` findUser
* http mapping: `/api/user/find`
* Returns
  * a list of users

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|password   |String |user's password|
|email    |String |user's email address|

## `POST` getUnfilteredUserList
* http mapping: `/api/user/userlist`
* Returns
  * unfiltered list of users

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|password   |String |user's password|

## `POST` getFilteredUserList
* http mapping: `/api/trip/fuserlist
* Returns
  * unfiltered list of users

|Parameters   |Type   | Description   |          
| ----------- |:-----:|:-------------:|
|username   |String |user's username|
|password   |String |user's password|