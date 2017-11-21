In conjunction with the wireframes, diagram a tree indicating your application's overall component structure.

Discuss how you will nest your components. If components will need containers, indicate what state and dispatch props they will need. For presentational components, discuss what props and state they will need.

Map out your React Routes with their respective components and paths.

See the sample for an example of this.

# Functional Component Hierarchy
* `Root`
    * `App`
        * `NavBar`
        * `Body`
        * `Footer` (Social Media Buttons, Copyrights)

## Navbar
* `NavBar`
    * Components
        * `SessionButtonsContainer` + `SessionButtons` (Logo, Demo, Sign Up, Log In)
        * State: `state`

## Session Form
* `SessionFormContainer`
    * `SessionForm`

## Session
* `Session`
    * Components
        * `SessionFormContainer` + `SessionForm`
        * Route: `/#/login` and `/#/signup`
        * State: `errors.login`

## Dashboard / Profile
* `DeckIndexContainer` / `ProfileIndexContainer`
    * `DeckIndex`
        * `DeckIndexItem`

## Deck Form
* `DeckFormContainer`
    * `DeckForm`

## Deck Show
* `DeckShowContainer`
    * `DeckShow`


## Card Form
* `CardFormContainer`
    * `CardForm`

## Card Show
* `CardShowContainer`
    * `CardShow`



## DeckSearch
* `DeckSearch`
   * Components
      * `DeckSearchIndexContainer` + `DeckSearchIndex`
      * Search by deckname or tag name
      * Route: `/#/`
      * State: `ui`
DeckSearchIndexItem
State: none (will be made with separate ajax)
