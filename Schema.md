# HipsterCamp Schema


### Users
| Column      | Data         | Details   |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key |
| first_name   | string     |  not null |
| last_name | string     |   not null |
| username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

### Listings
|Column|Data|Details|
|------|:---:|-----:|
|id|integer|not null, primary key|
|listing|string|not null|
|description|textarea|not null|
|check_in|string|not null|
|check_out|string|not null|
|cancellation_policy|string|not null|
|pets_allowed|boolean|not null|
|terrain|string|not null|
|price|integer|not null|
|max_capacity|integer|not null|
|type|string|not null|
|host_id|integer|not null, foreign key, indexed|

### ListingPhotos
|Column|Data|Details|
|------|:---:|-----:|
|id|integer|not null, primary key|
|listing_id|integer|not null, foreign key, indexed|
|image_url|string|not null, unique|

### Reviews
|Column|Data|Details|
|------|:---:|-----:|
|id|integer|not null, primary key|
|listing_id|integer|not null, foreign key, indexed|
|author_id|integer|not null, foreign key, indexed|
|body|textarea|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Reservations
|Column|Data|Details|
|------|:---:|-----:|
|id|integer|not null, primary key|
|listing_id|integer|not null, foreign key, indexed|
|guest_id|integer|not null, foreign key, indexed|
|start_date|date|not null|
|end_date|date|not null|
|num_guests|integer|not null|
