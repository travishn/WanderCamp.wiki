# HipsterCamp Routes

## Frontend Routes
* `/` - home page
* `/login`
* `/signup`
* `/listings or /discover` - listings/discover page
* `/listings/:listingId` - listings show page (includes reviews)
* `/listings/:listingId/reviews/new` - create new review
* `/listings/:listingId/reviews/:reviewsId/edit` - update a review

___

## API Endpoints

### `Users`
* `GET /api/users/:id` - user info (will include his/her bookings)
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `Listings`
* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
* `GET /api/listings/:id` - returns target listing

### `Bookings`
* `GET /api/users/:id/bookings` - returns all of a users bookings (Hmm.. do I need if I have get in users??)
* `POST /api/listings/:id/bookings`- creates booking for specific listing
* `DELETE /api/bookings/:id` - deletes booking

### `Reviews`
* `GET /api/listings/:id/reviews` - returns all reviews of specific listing
* `POST /api/listings/:id/reviews` - creates new review for specific listing
* `PATCH /api/reviews/:id` - updates specific review
* `DELETE /api/reviews/:id` - deletes specific review
