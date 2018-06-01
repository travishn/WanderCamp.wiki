# HipsterCamp Routes

## Frontend Routes
* `/login`
* `/signup`
* `/home`
* `/listings or /discover` - listings/discover page
* `/listings/:listingId` - listings show page (includes reviews)
* `listings/:listingId/reviews/:reviewsId/edit` - update a review

___

## API Endpoints

### `Users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - user info (will include his/her reservations)

### `Listings`
* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
* `GET /api/listings/:id` - returns target listing

### 'Reservations`
* `POST /api/listings/:id/reservations`- creates reservation for specific listing
* `DELETE /api/reservations/:id` - deletes reservation

