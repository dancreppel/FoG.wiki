# Postgres Database Schema
## `users`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `reviews`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, foreign key |
| `recommended` | boolean | not null |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users` 

* `game_id` references `games`
* index on `author_id`
* default for `recommended, default: false`

## `games`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed, unique |
| `description` | text | not null |
| `esrb` | string | not null |
| `developer` | string | not null |
| `publisher` | string | not null |
| `release_date` | datetime | not null |


* index on `title, unique: true`
* array for `genre, array: true`

## `games_genres`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `game_id` | integer | not null, indexed, foreign key |
| `genre_id` | integer | not null, indexed, foreign key |

* index on `game_id`
* index on `genre_id`

## `genres`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed, unique |

* index on `name, unique: true`

## `cart_items`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, foreign key |

* `user_id` references `users`
* `game_id` references `games`
* index on `user_id`

## `user_libraries`
| __column name__  | __data type__  | __details__  |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, foreign key |
| `owned` | boolean | not null |

* `user_id` references `users`
* `game_id` references `games`
* index on `user_id`
* default for `owned default: false`