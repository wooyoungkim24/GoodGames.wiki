# /login
**Log in Page**
This page displays a log in form.

`* GET /login`

`* POST /login`

# /signup
**Sign up Page**
This page displays a signup form

`* GET /signup`

`* POST /signup`

# /games
This page displays the database of 'existing' games that have been released, as well as a navigation bar with login/signup or logout buttons. Each game has a button/dropdown so that the user can add a game to one of their collections only if the user is logged in.

`* GET /games`

# /games/:id
This page shows the full information for a game with the given id. The user will be able to read the game's description, and if they are logged in, be able to leave a review and/or add the game to their collection of choice.

`* GET /games/:id`

`* GET /games/:id/reviews`

`* GET /games/:id/reviews/new`

# /games/:id/reviews
This page shows all reviews for a given game's id. If a review belongs to the logged in user, then the user will be able to delete it.

`* GET /games/:id/reviews/new`

`* POST /games/:id/reviews`

`* DELETE /games/:id/reviews`

# /collections
This page displays the logged in user's collections that they have gathered. Each collection will show the 5 most recently added games to the collection. The user will be able to click on the name of the collection and be taken to that collection's page, which shows all games that belong to said collection.

`* GET /collections`

`* POST /collections`

# /collections/:id
This page will show all games that have been added to the collection with most recently added games at the top and oldest at the bottom. The user will also be able to remove a game from the collection if they choose with a button provided.

`* GET /collections/:id`

`* POST /collections/:id`

`* DELETE /collections/:id`
