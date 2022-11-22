![image](https://user-images.githubusercontent.com/17817050/203413912-6eaf3845-eafc-488c-8902-b503e075963c.png)

## USERS
`GET /api/users/:userid`
* Returns the information for one user

## SESSIONS

`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## FOOD LOGS

`GET /api/food/diary/:diaryid`
* Returns all the food logs in a diary

`POST /api/food/`
* Create a new food log 

`GET /api/food/:foodlogid`
* View details of an existing food log

`PUT /api/food/:foodlogid`
* Edit an existing food log

`DELETE /api/food/:foodlogid`
* Delete an existing food log

## EXERCISE LOGS

`GET /api/exercise/diary/:diaryid`
* Returns all the exercise logs in a diary

`GET /api/exercise/:exerciselogid`
* View details of an existing exercise log

`POST /api/exercise/`
* Create a new exercise log 

`PUT /api/exercise/:exerciselogid`
* Edit an existing exercise log

`DELETE /api/food/:exerciselogid`
* Delete an existing exercise log