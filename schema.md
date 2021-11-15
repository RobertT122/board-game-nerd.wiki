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

### `games`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `name` | string | not null |
| `description` | string | not null |
| `designer_id` | string | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `designer_id` references `designers`
* index on `designer_id`

### `designers`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


### `reviews`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `rating` | integer | not null |
| `body` | string | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `game_id` references `games`
* index on `[:game_id, :user_id], unique: true]`

### `tags`
| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `game_tags`

| column name | data type | details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key |
| `tag_id` | integer | not null, indexed, foreign key |
| `game_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `tag_id` references `tags`
* `game_id` references `games`
* index on `[:game_id, :tag_id], unique: true]`
