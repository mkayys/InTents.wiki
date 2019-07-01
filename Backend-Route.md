# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
`users`
* `GET/api/users` - user search and can see their reviews, trips, listed spots
* `POST/api/users` - sign up

`session`
* `POST/api/session` - log in
* `DELETE/api/session` - log out

`spots`
* `GET/api/spots`
* `GET/api/spots/:id` - returns a spot
* `POST/api/spots - creates a spot
* `PATCH/api/spots/:id - edits a spot
* `DELETE/api/spots/:id - removes a spot