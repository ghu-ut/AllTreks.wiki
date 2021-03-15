## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| firstname       | string    | not null                  |
| lastname        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## parks

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      | not null              |
| contact     | string    | not null              |
| park_type   | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## hikes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| description | text      | not null              |
| difficulty  | string    | not null              |
| distance    | float     | not null              |
| route_type  | string    | not null              |
| park_id     | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `park_id` references `parks`
* index on `name`
* index on `park_id`

## reviews

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| rating        | integer   | not null              |
| activity_date | date      | not null              |
| review_text   | text      | not null              |
| user_id       | integer   | not null, indexed     |
| hike_id       | integer   | not null, indexed     |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users`
* `hike_id` references `hikes`
* index on `user_id`
* index on `hike_id`

## photos

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| photo_date  | date      | not null              |
| caption     | string    | not null              |
| user_id     | integer   | not null, indexed     |
| hike_id     | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users`
* `hike_id` references `hikes`
* index on `user_id`
* index on `hike_id`