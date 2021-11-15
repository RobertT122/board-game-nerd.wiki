```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "tabletop_king12",       
      },
      25: {
        id: 25,
        username: "euro_gamer34",
      }
    },
    list: {
      game_ids: [4, 2, 5]
    },
    games: {
      2: {
        id: 2,
        name: "Settlers of Catan",
        description: "A game about colonizing the land of Catan",
        designer_id: 2
      },
      4: {
        id: 4,
        name: "Ethnos",
        description: "Build Bands of  Giants, merfolk, haflings and many other mythical creatures",
        designer_id: 1
      },
      5: {
        id: 5,
        name: "Blitzkreig",
        description: "Recreate WW2 in 20 minutes",
        designer_id: 1
      }
    },
    designers: {
      1: {
        id: 1,
        name: "Paolo Mori",
      },
      2: {
        id: 2,
        name: "Klaus Teuber",
      }
    },
    reviews: {
      2: {
        id: 2,
        rating: 8,
        body: "Game is good",
        user_id: 11,
        game_id: 2,
      },
      19: {
        id: 19,
        rating: 5,
        body: "Game is okay",
        user_id: 25,
        game_id: 2
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    review: ["Review requires a rating"],
  },
  session: { currentUserId: 25 }
}