# HipsterCamp Routes

## HTML
* `GET #StaticPagesController#root`

## Front End Routes
* `/` - home page
* `/login`
* `/signup`
* `/listings or /discover` - listings/discover page
* `/listings/:listingId` - listings show page (includes reviews)

___

## API Endpoints

### `Users`
* `GET /api/users/:listingId` - user info (BONUS: will include his/her bookings)
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `Listings`
* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
* `GET /api/listings/:listingId` - returns target listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:listingId` - updates specific listing
* `DELETE /api/listings/:listingId` - deletes specific listing

### `Bookings`
* `POST /api/listings/:listingId/bookings`- creates booking for specific listing
* `DELETE /api/bookings/:listingId` - deletes booking

### `Reviews`
* `GET /api/listings/:listingId/reviews` - returns all reviews of specific listing
* `POST /api/listings/:listingId/reviews` - creates new review for specific listing
* `PATCH /api/reviews/:listingId` - updates specific review
* `DELETE /api/reviews/:listingId` - deletes specific review
