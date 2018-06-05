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
      

## Home Page
* Route: `/`
* State: 
* Components: 
  * `SearchFormContainer`
    * `SearchForm`
  * `ListingsIndexItem`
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
  * `ListingsIndexContainer`
    * `ListingsIndex`
      * `ListingsIndexItem`
  * `SearchFormContainer`
    * `SearchForm`
  * `FiltersIndexContainer`
    * `FiltersIndex`
      * `FiltersIndexItem`
<br>
[[images/DiscoverPage.png]]

## Listing/Reviews
* `ListingContainer` + `Listing`
* Route: `/#/listings/:listingId`
* State: `listings[:id]`, `reviews[:id]`
* Components: * `ReviewsIndexContainer`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
<br>

* `NewReviewContainer` + `EditReviewContainer`
  * `ReviewForm`
  * `/#/reviews/new`, `/#/reviews/:reviewId/edit`
  * State: `errors.reviewForm`
<br>
[[images/ListingPage.png]]


## Bookings
* `BookingContainer`
  * `Booking`