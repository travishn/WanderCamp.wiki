# HipsterCamp Schema


## Users
| Column      | Data         |    Details<!-- .element: style="text-align:center;" -->    |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key |
| first_name   | string     |  not null |
| last_name | string     |   not null |
| username | string | not null |
| password_digest | string | not null |
| session_token | string | not null |