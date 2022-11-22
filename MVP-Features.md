## 1. New account creation, log in, log out, and guest/demo login

* New users can register a new account using username, email, and password. Registration form includes data validations for all fields.
* Returning users can log in to their account with valid credentials.
* Users can use a demo log in to try the site.
* Users cannot browse the site without logging in.
* Logged out users are directed to the home page.

## 2. Log Food to Diary

* Logged in users can log (add) food in their food diary; they will be directed to the "add food" page where they enter a keyword to find the food they ate (food information will be fetched through an external api - https://docs.google.com/document/d/1_q-K-ObMTZvO0qUEAxROrN3bwMujwAN25sLHwJzliK0/edit ), select the food they wish to log, then enter the details (quantity, unit, to which meal); upon successful addition, they will be redirected to the food diary page.
* Logged in users can view all of the food logged in their food diary.
* Logged in users can edit and delete the food logged in their food diary.
* Nutritional values will be calculated at the bottom of their food diary.
* (bonus) Warning for foods containing high saturated fat/ added sugar/ sodium content -- possible tailored messages to user's medical condition/ goals (eg: "food contains gluten" for users with celiac disease)
* (bonus) Clicking on the logged food will show a modal containing its nutritional values

## 3. Log Exercise to Diary

* Logged in users can log (add) exercise in their exercise diary; they will be directed to the "add exercise" page where they enter a keyword to find the exercise they did (exercise information will be fetched through an external api - https://docs.google.com/document/d/1_q-K-ObMTZvO0qUEAxROrN3bwMujwAN25sLHwJzliK0/edit ), select the exercise they wish to log, then enter the details (duration); upon successful addition, they will be redirected to the exercise diary page.
* Logged in users can view all of the exercises logged in their exercise diary.
* Logged in users can edit and delete the exercises logged in their exercise diary.
* Total calories burned will be calculated at the bottom of their exercise diary.

## 4. Log Health Data to Diary

* CRUD like the other diaries
* Daily log of weight (optional progress photo) - will calculate BMI
* For users with existing medical conditions, option to log their relevant health data - (HTN - blood pressure; Diabetes - blood sugar)

## 5. List of My Diaries

* CRUD
* List of the diaries by date - with summary of food/ exercise/ health data logs

## 6. (Bonus) User Profile
* Users will be prompted to enter more information under their profile page - medical conditions, dietary restrictions/ preferences, height, weight, (body measurement)

## 7. (Bonus) Set goals & predict progress
* Users can set weight loss/gain goals and timelines, system will calculate the recommended daily goals (calories/ carbs/ fat/ protein/ sodium/ sugar)
* Will recommend realistic weight loss/gain goals
* Will recommend specific goals/limits for users with medical conditions - sodium limit for users with high blood pressure, sugar limit for users with diabetes, cholesterol limit for users with hypercholesterolemia/ history of stroke etc
* Alternatively users can customize their own daily goals to meet
* "if everyday is like today, you'll reach your goal in xxx days/ you'll weigh xxx kg in 4 weeks"

## 8. (Bonus) Weight/ BMI History Diagram

## 9. (Bonus) Recipe & Custom Recipe
* connected to external recipe API - https://developer.edamam.com/edamam-docs-recipe-api

## 10. (Bonus) Search
* users can search for recipes
## 11. (Bonus) Favorites
* users can save recipe to "favorite" list
## 12. (Bonus) Recommendation
* "Recipes you might like"
* tailored to user's medical conditions/ goals
## 13. (Bonus) Status
* users can post status that shows up on other members' feed
## 14. (Bonus) Like/ Comment
* users can interact with others' posted statuses
## 15. (Bonus) Message
* websocket
* private message other members
## 16. (Bonus) AI Bot
* evil cheese-pirate suggesting things to do (aka things to avoid) as he'll try to sabotage your progress
* <img src="https://pbs.twimg.com/media/FiCMgWqXkAQcISZ?format=jpg&name=large" width=180px height=180px></img>

