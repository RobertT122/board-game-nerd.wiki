# Postgres Database Schema

### `users`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username: unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `game`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `name` | string | not null |
| `description` | string | not null |
| `designer_id` | string | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `designer_id` references `designer`
* index on `designer_id`

### `designer`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


### `review`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `rating` | integer | not null |
| `body` | string | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `user`
* `game_id` references `game`
* index on `[:game_id, :user_id], unique: true]`

