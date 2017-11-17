Create a basic illustration of your state shape. Think about what information you need to store for your app to work, and how best to organize it to minimize duplication and maximize ease of access.

```
{
  entities: {
    decks: {
        id: 1,
        title: "Ruby"
        author_id: 11,
        likes: 12
      }
    cards: {
      1: {
        id: 1,
        keyword: "displayed on front of the card"
        body: "displayed on background of the card",
        author_id: 11,
        deck_id: 1,


        // current_user_flag allows us to know if current user has flagged this card for further review
        current_user_flag: false

        // current_user_deflat allows us to know if current user as mastered this card and no longer wants to see it as often
        current_user_deflag: false
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    cardForm: ["Chirp body cannot be blank"],
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}

```