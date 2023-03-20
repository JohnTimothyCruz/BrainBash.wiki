# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the signup modal:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the signup or login modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation sidebar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Classes

### Create Classes

* As a logged in user, I want to be able to post new classes.
  * When I'm on the new class modal:
    * I can write and submit a new class.
      * So that I can share my card decks with my friends.

### Viewing Classes

* As a logged in _or_ logged out user, I want to be able to view a selection of classes organized by subject.
  * When I'm on the `/subjects` page:
    * I can view all the subjects and search classes in them.
      * So that I can find and interact with the classes of others.

* As a logged in _or_ logged out user, I want to be able to view a specific class and its associated deck and flashcards.
  * When I'm on the `/class/:id` page:
    * I can view the preview of the class, as well as the associated decks, and learners.
      * So that I can read class information.

### Updating Classes

* As a logged in user, I want to be able to edit my classes by clicking an Edit button associated with the class anywhere that class appears.
  * When I'm on the `/dashboard/:id` page:
    * I can click "Edit" to make permanent changes to classes I have posted.
      * So that I can fix any errors I make in my class.

### Deleting Classes

* As a logged in user, I want to be able to delete my Classes by clicking a Delete button associated with the class anywhere that class appears.
  * When I'm on the `/dashboard/:id` page:
    * I can click "Delete" to permanently delete a class I have posted.
      * So that when I no longer need that class I can delete it.

## Flashcards

### Create Flashcards

* As a logged in user, I want to be able to post new flashcards in a deck.
  * When I'm on the edit deck page:
    * I can write and submit a new flashcard.
      * So that I can update the deck.

### Viewing Flashcards

* As a logged in _or_ logged out user, I want to be able to view a selection of flashcards organized by the author of the deck.
  * When I'm on the `/decks/:id` page:
    * I can view all the flashcards in the class.
      * So that I can preview the flashcards in the deck.

* As a logged in user, I want to be able to view a deck and study its associated flashcards.
  * When I'm on the `/decks/:id/study` page:
    * I can view the flashcards of the deck.
      * So that I can study the flashcards.

### Updating Flashcards

* As a logged in user, I want to be able to edit my flashcards by clicking an Edit button associated with the deck anywhere that deck appears.
  * When I'm on the `/dashboard/decks/:id` page:
    * I can click "Edit" to make permanent changes to flashcards I have posted.
      * So that I can fix any errors I make in my flashcards.

### Deleting Flashcards

* As a logged in user, I want to be able to delete my flashcards by clicking a Delete button associated with the flashcard in the page housing the associated deck.
  * When I'm on the `/dashboard/decks/:id` page:
    * I can click "X" to permanently delete a flashcard I have posted.
      * So that when I no longer need that flashcard I can delete it.