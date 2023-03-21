# Database Schema and Backend Routes
## Database Schema
![image](https://user-images.githubusercontent.com/112726832/226657820-cccfabfc-1ce9-4fed-bcad-43d3c68480f0.png)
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
### Likes
`POST /api/likes/classes/:id`
* Creates a like
`DELETE /api/likes/classes/:id`
* Deletes a like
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