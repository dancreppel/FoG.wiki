```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "danny123",
        email: "danny@gmail.com",
        review_ids: [1, 2],
        cart_id: 1,
        wishlist_id: 1,
        library_id: 1
      },
      2: {
        id: 2,
        username: "tusky",
        email: "tusky@yahoo.com",
        review_ids: [3],
        cart_id: 2,
        wishlist_id: 1,
        library_id: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        recommended: true,
        body: "amazing game",
        author_id: 1,
        game_id: 1
      },
      2: {
        id: 2,
        recommended: false,
        body: "terrible game",
        author_id: 1,
        game_id: 2
      },
      3: {
        id: 3,
        recommended: false,
        body: "game is meh",
        author_id: 2,
        game_id: 2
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
        release_date: "07-27-17",
        genre_ids: [1, 2],
        review_ids: [1]
      },
      2: {
        id: 2,
        title: 'League Of Legends',
        description: "worse doata",
        esrb: "T",
        developer: "RiotGames",
        publisher: "RiotGames",
        release_date: "10-27-09",
        genre_ids: [3],
        review_ids: [2, 3]
      }
    },
    genre: {
      1: {
        id: 1,
        name: 'action',
        game_ids: [1]
      },
      2: {
        id: 2,
        name: 'fps',
        game_ids: [1]
      },
      3: {
        id: 3,
        name: 'moba',
        game_ids: [2]
      }
    },
    cart: {
      1: {
        id: 1,
        game_ids: [5, 6]
      },
      2: {
        id: 2,
        game_ids: [11, 9]
      }
    },
    wishlist: {
      1: {
        id: 1,
        game_ids: [3, 4]
      },
      2: {
        id: 2,
        game_ids: [4, 5]
      }
    },
    library: {
      1: {
        id: 1,
        game_ids: [1, 2]
      },
      2: {
        id: 2,
        game_ids: [2]
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}