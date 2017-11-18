## Frontend Routes

* `/login`
* `/signup`
* `/welcome` - welcome homepage
* `/users/:userId` - user profile
* `/:deckId/new` - create a deck
* `/:deckId/:cardId/new` - create a card that belongs to a deck
* `/:deckId/:cardId` - card show
* `/:deckId/:cardId/edit` - update a card


## API Endpoints

### users

* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

### decks

* `GET /api/deck` - returns relevant deck (filtered by data/params)
* `GET /api/deck/:deckId` - returns deck
* `POST /api/deck` - creates a deck
* `PATCH /api/deck/:deckId` - edit a deck
* `DELETE /api/deck/:deckId` - remove a deck

### cards

* `GET /api/card` - returns relevant card (filtered by data/params)
* `GET /api/card/:cardId` - returns card
* `POST /api/card` - creates a card
* `PATCH /api/card/:cardId` - edit a card
* `DELETE /api/card/:cardId` - remove a card

### likes

* `POST /api/likes` - like a deck
* `DELETE /api/likes` - unlike a deck