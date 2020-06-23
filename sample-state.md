```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "danny123",
        reviewIds: [1, 2],
        cartId: 1,
        wishlistId: 1,
        libraryId: 1
      },
      2: {
        id: 2,
        username: "tusky",
        reviewIds: [3],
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
        releaseDate: "07-27-17",
        genreIds: [1, 2],
        reviewIds: [1]
      },
      2: {
        id: 2,
        title: 'League Of Legends',
        description: "worse doata",
        esrb: "T",
        developer: "RiotGames",
        publisher: "RiotGames",
        releaseDate: "10-27-09",
        genreIds: [1, 3],
        reviewIds: [2, 3]
      }
    },
    genre: {
      1: {
        id: 1,
        name: 'action',
        gameIds: [1, 2]
      },
      2: {
        id: 2,
        name: 'fps',
        gameIds: [1]
      },
      3: {
        id: 3,
        name: 'moba',
        gameIds: [2]
      }
    },
    cart: {
      1: {
        id: 1,
        gameIds: [5, 6]
      },
      2: {
        id: 2,
        gameIds: [11, 9]
      }
    },
    wishlist: {
      1: {
        id: 1,
        gameIds: [3, 4]
      },
      2: {
        id: 2,
        gameIds: [4, 5]
      }
    },
    library: {
      1: {
        id: 1,
        gameIds: [1, 2]
      },
      2: {
        id: 2,
        gameIds: [2]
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
  session: { currentUserId: 25 }
}