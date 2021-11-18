# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users/` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` = log out

### `games`
* `GET /api/games/` - gets an ordered list of games for the relevant category (filtered by `data`/`params`)
* `GET /api/games/:id` - gets information on a specific game

### `reviews`
* `GET /api/reviews/` - retrieves all the reviews for a certain game (filtered by `data`/`params`)
* `GET /api/review/:id` - retrieves 
* `POST /api/reviews/` - creates a new review
* `PATCH /api/reviews/:id` - updates an existing review
* `DELETE /api/reviews/:id` - deletes an existing review

### `categories`
* `GET /api/categories` - retrieves all categories