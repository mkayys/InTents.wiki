# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
#### `users`
* `GET/api/users` - user search and can see their reviews, trips, listed spots
* `POST/api/users` - sign up

#### `session`
* `POST/api/session` - log in
* `DELETE/api/session` - log out

#### `spots`
* `GET/api/spots` - returns all spots
* `GET/api/spots/:spot_id` - returns a spot
* `DELETE/api/spots/:spot_id` - removes a spot

#### `bookings`
* `GET/api/bookings` - returns all bookings
* `POST/api/bookings/:booking_id` - make a booking
* `DELETE/api/bookings/:booking_id` - cancel a booking

#### `reviews`
* `GET/api/reviews` - returns all reviews
* `POST/api/reviews/:review_id` - create a review
* `DELETE/api/reviews/:review_id` - remove a review