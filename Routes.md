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
* `GET /api/users/:id` - user info (will include his/her reservations)
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `Listings`
* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
* `GET /api/listings/:id` - returns target listing

### `Reservations`
* `GET /api/users/:id/reservations` - returns all of a users reservations (Hmm.. do I need if I have get in users??)
* `POST /api/listings/:id/reservations`- creates reservation for specific listing
* `DELETE /api/reservations/:id` - deletes reservation

### `Reviews`
* `GET /api/listings/:id/reviews` - returns all reviews of specific listing
* `POST /api/listings/:id/reviews` - creates new review for specific listing
* `PATCH /api/reviews/:id` - updates specific review
* `DELETE /api/reviews/:id` - deletes specific review
