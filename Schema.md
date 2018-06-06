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

* index on `username, unique: true`
* index on `session_token, unique: true`

### `Listings`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`host_id`|integer|not null, foreign key, indexed|
|`title`|string|not null, indexed, unique|
|`description`|textarea|not null|
|`check_in`|string|not null, indexed|
|`check_out`|string|not null, indexed|
|`cancellation_policy`|string|not null|
|`pets_allowed`|boolean|not null|
|`terrain`|string|not null|
|`price`|integer|not null|
|`capacity`|integer|not null|
|`type`|string|not null|

* index on `host_id`, which references the `Users` table
* index on `title, unique: true`
* index on `check_in` and `check_out` as quick search fields

### `ListingPhotos`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`img_url`|string|not null, unique|

* index on `listing_id`, which references the `Listings` table

### `Activities`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`activity`|string|not null|

### `ListingActivities`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`activity_id`|integer|not null, foreign key, indexed|

* index on `listing_id`, which references the `Listings` table
* index on `activity_id`, which references the `Activities` table

### `Reviews`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`author_id`|integer|not null, foreign key, indexed|
|`body`|textarea|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime||

* index on `listing_id`, which references the `Listings` table
* index on `author_id`, which references the `Users` table

### `Bookings`
|Column|Data|Details|
|:------:|:---:|:-----:|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null, foreign key, indexed|
|`guest_id`|integer|not null, foreign key, indexed|
|`start_date`|date|not null, indexed|
|`end_date`|date|not null, indexed|
|`num_guests`|integer|not null, indexed|

* index on `listing_id`, which references the `Listings` table
* index on `guest_id`, which references the `Users` table
* index on `start_date`, `end_date`, and `num_guests` as quick search fields
