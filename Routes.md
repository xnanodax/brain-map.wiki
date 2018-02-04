## Frontend Routes

* `/login`
* `/signup`
* `/deck` - welcome homepage
* `/users/:userId` - user profile
* `/:deckId/new` - create a deck
* `/deck/view/:deckId` - view/update a deck and view/update cards within a deck
* `/study/:deckId` - study a deck


## API Endpoints

### users

* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

### session
* `POST` `/api/session` - login
* `DELETE` `/api/session` - logout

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

### tags

* `POST /api/tag` - add a tag
* `DELETE /api/tag` - delete a tag

## HTML
* `GET` / `StaticPagesController#root`