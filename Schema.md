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

