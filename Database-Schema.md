# Database Schema and Backend Routes
## Database Schema
![image](https://user-images.githubusercontent.com/112726832/226684721-641549e7-8ad1-4c53-83ec-0ad6835a600c.png)
## Backend Routes
### User
`GET /api/users`
* Returns the information for all users
`GET /api/users/:id`
* Returns the information for one user
### Sessions
`GET /api/auth/`
* Returns the information for the logged in user
`POST /api/auth/signup`
* Signs a new user up
`POST /api/auth/login`
* Logs in a user
`DELETE /api/auth/`
* Logs out a user
### Classes
`GET /api/classes`
* Returns the information for all classes
`GET /api/classes/:id`
* Returns the information for one class
`GET /api/classes/:id/decks`
* Returns all decks from a class
`POST /api/classes`
* Creates a new class
`PUT /api/classes/:id`
* Edits a class
`DELETE /api/classes/:id`
* Deletes a class
### Learners
`POST /api/learners/classes/:id`
* Adds a learner to a class
`DELETE /api/learners/classes/:id`
* Removes a learner from a class
### Decks
`GET /api/decks/:id`
* Returns the information of a deck
`GET /api/decks/:id/flashcards`
* Returns all the flashcards for a deck
`POST /api/decks/:id`
* Creates a deck
`PUT /api/decks/:id`
* Edits a deck
`DELETE /api/decks/:id`
* Deletes a deck
### Flashcards
`POST /api/flashcards/:id`
* Creates a flashcard
`PUT /api/flashcards/:id`
* Edits a flashcard
`DELETE /api/flashcards/:id`
* Deletes a flashcard