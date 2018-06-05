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
* `DiscoverContainer`
  * `Discover`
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

## Listing
* Route: `/#/listings/:listingId`
* State: listings[:id]
* Components:
  * `ListingContainer`
    * `Listing`
<br>
[[images/ListingPage.png]]

## Reviews
* `ReviewsIndexContainer`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
* `ReviewFormContainer`
  * `ReviewForm`

## Bookings
* `BookingContainer`
  * `Booking`