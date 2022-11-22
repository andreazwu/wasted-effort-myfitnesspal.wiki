## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the profile dropdown menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Log Food to Diary

### Create Food Log

* As a logged in user, I want to be able to log a new food.
  * When I'm on the `/food/diary` page:
    * I can click on the "Add Food" button to be directed to the `/food/search` page:
      * I can type in a keyword to search for the food I wish to log.
      * From the list of search results, I can select the food that most closely match the food I wish to log.
      * I can enter the details regarding the food - quantity, unit/ serving size, to which meal (breakfast/ lunch/ dinner/ snacks).

### Viewing Food Log

* As a logged in user, I want to be able to view all of the food logs in my food diary.
  * When I'm on the `/food/diary` page:
    * I can view all the food logs sorted by meal (breakfast/ lunch/ dinner/ snacks)
    * I can view the calculated nutritional intake for the day at the bottom of the food diary.


### Updating Food Log

* As a logged in user, I want to be able to update the food logs in my food diary.
  * When I'm on the `/food/diary` page:
    * I can click on the "edit" button by the food log I wish to modify:
      * So I could make permanent changes to a food log I have posted via a modal.

### Deleting Food Log

* As a logged in user, I want to be able to delete the food logs in my food diary.
  * When I'm on the `/food/diary` page:
    * I can click on the "delete" button by the food log I wish to remove:
      * So that when I realize I shouldn't have logged a food item, I can easily remove it.


## Log Exercise to Diary

### Create Exercise Log

* As a logged in user, I want to be able to log a new exercise.
  * When I'm on the `/exercise/diary` page:
    * I can click on the "Add Exercise" button to be directed to the `/exercise/search` page:
      * I can type in a keyword to search for the exercise I wish to log.
      * From the list of search results, I can select the exercise that most closely match the exercise I wish to log.
      * I can enter the details regarding the exercise - duration/ intensity.

### Viewing Exercise Log

* As a logged in user, I want to be able to view all of the exercise logs in my exercise diary.
  * When I'm on the `/exercise/diary` page:
    * I can view all the exercise logs
    * I can view the calculated total calories burned at the bottom of the exercise diary.


### Updating Exercise Log

* As a logged in user, I want to be able to update the exercise logs in my food diary.
  * When I'm on the `/exercise/diary` page:
    * I can click on the "edit" button by the exercise log I wish to modify:
      * So I could make permanent changes to an exercise log I have posted via a modal.

### Deleting Exercise Log

* As a logged in user, I want to be able to delete the exercise logs in my exercise diary.
  * When I'm on the `/exercise/diary` page:
    * I can click on the "delete" button by the exercise log I wish to remove:
      * So that when I realize I shouldn't have logged an exercise, I can easily remove it.