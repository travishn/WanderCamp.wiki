# HipsterCamp Schema


### `Users`
| Column      | Data         | Details   |
| :-------------: |:-------------:| :-----:|
| `id`    | integer | not null, primary key |
| `first_name`   | string     |  not null |
| `last_name` | string     |   not null |
| `username` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `zipcode` | integer | not null |
|`img_url` | string | not null
| `session_token` | string | not null, indexed, unique |

### `Listings`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`host_id`|integer|not null, foreign key, indexed|
|`listing`|string|not null|
|`description`|textarea|not null|
|`check_in`|string|not null|
|`check_out`|string|not null|
|`cancellation_policy`|string|not null|
|`pets_allowed`|boolean|not null|
|`terrain`|string|not null|
|`price`|integer|not null|
|`capacity`|integer|not null|
|`type`|string|not null|

### `ListingPhotos`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`img_url`|string|not null, unique|

### `Activities`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`activity`|string|not null|

### `Reviews`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`author_id`|integer|not null, foreign key, indexed|
|`body`|textarea|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime||

### `Bookings`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`guest_id`|integer|not null, foreign key, indexed|
|`start_date`|date|not null|
|`end_date`|date|not null|
|`num_guests`|integer|not null|
