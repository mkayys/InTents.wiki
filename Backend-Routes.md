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
* `GET/api/spots/:spotId` - returns a spot
* `DELETE/api/spots/:spotId` - removes a spot

#### `bookings`
* `GET/api/bookings` - returns all bookings
* `POST/api/bookings/:bookingId` - make a booking
* `DELETE/api/bookings/:bookingId` - cancel a booking

#### `reviews`
* `GET/api/reviews` - returns all reviews
* `POST/api/reviews/:reviewId` - create a review
* `DELETE/api/reviews/:reviewId` - remove a review