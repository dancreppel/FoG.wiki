```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "danny123",
        cartId: 1,
        wishlistId: 1,
        libraryId: 1
      },
      2: {
        id: 2,
        username: "tusky",
        cartId: 2,
        wishlistId: 1,
        libraryId: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        recommended: true,
        body: "amazing game",
        authorId: 1,
        gameId: 1
      },
      2: {
        id: 2,
        recommended: false,
        body: "terrible game",
        authorId: 1,
        gameId: 2
      },
      3: {
        id: 3,
        recommended: false,
        body: "game is meh",
        authorId: 2,
        gameId: 2
      }
    },
    games: {
      1: {
        id: 1,
        title: 'Escape From Tarkov',
        description: "Rpg looter shooter",
        esrb: "M",
        developer: "BattleStateGames",
        publisher: "BattleStateGames",
        price: 44.99,
        releaseDate: "07-27-17"
      },
      2: {
        id: 2,
        title: 'League Of Legends',
        description: "worse doata",
        esrb: "T",
        developer: "RiotGames",
        publisher: "RiotGames",
        price: 0.00,
        releaseDate: "10-27-09"
      }
    },
    gamesGenres: {
      1: {
        id: 1,
        genreId: 1,
        gameId: 1
      },
      2: {
        id: 2,
        genreId: 2,
        gameId: 1
      }, 
    },
    genre: {
      1: {
        id: 1,
        name: 'action'
      },
      2: {
        id: 2,
        name: 'fps'
      },
      3: {
        id: 3,
        name: 'moba'
      }
    },
    cartItems: {
      1: {
        id: 1,
        gameId: 5
      },
      2: {
        id: 2,
        gameId: 11
      }
    },
    libraryGames: {
      1: {
        id: 1,
        gameId: 1,
        owned: true,
      },
      2: {
        id: 2,
        gameId: 2,
        owned: false
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Username already taken", "Password length too short"],
    reviews: ["Body must not be empty"],
    game: ["Game not found"]
  },
  sessionUser: { id: 25, username: 'danny123' } 
}