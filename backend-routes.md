## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
  * `GET /api/users/:id` - returns a user's information
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `cart`
  * `GET /api/users/:id/cart` - returns a user's cart items
  * `POST /api/users/:id/cart` - add game to user's cart

### `wishlist`
  * `GET /api/users/:id/wishlist` - returns a user's wishlist items
  * `POST /api/users/:id/wishlist` - add game to user's wishlist

### `library`
  * `GET /api/users/:id/library` - returns a user's library items
  * `POST /api/users/:id/library` - add game to user's library

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `reviews`
  * `GET /api/reviews` - returns information on all reviews
  * `POST /api/reviews` - create a review

### `genres`
  * `GET /api/genres` - returns information on all genres
### `games`
  * `GET /api/games` - returns information on all games