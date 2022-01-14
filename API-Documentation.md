# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Add To Collections
* A logged in user may add a game to one of their collections, or remove it from their collections without causing a refresh/redirect.
    * POST /api/collections/:id
    * DELETE /api/collections/:id