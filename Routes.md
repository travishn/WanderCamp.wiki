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

### `users`
* `POST api/users` - sign up

### `listings`
* `GET api/listings` - returns relevant listings (filtered by `data`/`params`)