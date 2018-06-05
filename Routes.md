# HipsterCamp Routes

## HTML
* `GET #StaticPagesController#root`

## Front End Routes
* `/` - home page
* `/login`
* `/signup`
* `/listings or /discover` - listings/discover page
* `/listings/:listingId` - listings show page (includes reviews)
* `/users/:userId` - (BONUS: profile page with all of user's bookings)

___

## API Endpoints

### `Users`
* `GET /api/users/:user_id` - user info (BONUS: will include user's bookings)
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `Listings`
* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
* `GET /api/listings/:listing_id` - returns target listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:listing_id` - updates specific listing
* `DELETE /api/listings/:listing_id` - deletes specific listing

### `Bookings`
* `POST /api/listings/:listing_id/bookings`- creates booking for specific listing
* `DELETE /api/bookings/:listing_id` - deletes booking

### `Reviews`
* `GET /api/listings/:listing_id/reviews` - returns all reviews of specific listing
* `POST /api/listings/:listing_id/reviews` - creates new review for specific listing
* `PATCH /api/reviews/:listing_id` - updates specific review
* `DELETE /api/reviews/:listing_id` - deletes specific review
