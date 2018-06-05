# HipsterCamp Component Hierarchy

## General
* `Root`
  * `App`
    * `Navbar`
    * `Main`
    * `Footer`

## NavBar
  * `NavBar`
  * State: `session`
  * Components:
    * `SessionButtonsContainer` + `SessionsButton`
    * `SearchFormContainer`
      * `SearchForm`
      

## Home Page
* Route: `/`
* State: `listings[:id]`
* Components: 
  * `ListingsIndexItem`
  * `SearchFormContainer`
    * `SearchForm`

<br>

[[images/HomePage.png]]

## Session Form
* `LoginFormContainer + SignUpFormContainer`
    * `SessionForm`
* Route: `/#/login` and `/#/signup`
* State: `errors.login`
  
<br>
[[images/SessionForm.png]]
<br>

## Discover
* `DiscoverContainer` + `Discover`
* Route: `/#/discover`
* State: `listings`
* Components:
  * `ListingsIndexContainer` + `ListingsIndex`
    * `ListingsIndexItem`
  * `FiltersIndexContainer` + `FiltersIndex`
    * `FiltersIndexItem`
<br>
[[images/DiscoverPage.png]]

## Listing/Reviews
* `ListingContainer` + `Listing`
* Route: `/#/listings/:listingId`
* State: `listings[:listingId]`, `reviews[:listingId]`
* Components: `ReviewsIndexContainer` + `ReviewsIndex`
  * `ReviewsIndexItem`
<br>

* `ReviewsIndexContainer` + `ReviewsIndex`
* Route: `/listings/:listingId`
* State: `reviews`, `users`
* Components:
  * `ReviewsIndexItem`
    * State: `reviews[:listingId]`, `users[:listingId]`

<br>

* `BookingContainer` + `Booking`
  * Route: `/listings/:listingId`
  * State: `listings[:listingId]`, `bookings`

<br>

[[images/ListingPage2.png]]

<br>

* `NewReviewContainer` + `EditReviewContainer`
  * `ReviewForm`
* Routes: `/#/reviews/new`, `/#/reviews/:reviewId/edit`
* State: `errors.reviewForm

<br>`

[[images/ReviewPage.png]]
