## Frontend Routes

* `/`
  * `Home`
  * `CategoriesList`
    * `CategoryItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/games/page/:gameId`
  * `GameShow`
    * `GameDetails`
    * `ReviewForm`/`CurrentUserReview`
    * `GameReviews`
* `/games/list/:category_name`
  * `GamesList`
    * `List Item`