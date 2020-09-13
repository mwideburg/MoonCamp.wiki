## `Users`
| column name     | integer  | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| host            | boolean  | not null, default: false  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

* index on `username, unique:true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## Spots
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| host_id     | integer   | not null, indexed     |
| title       | string   | not null              |
| longitude   | integer  | not null, indexed     |
| latitude    | integer  | not null, indexed     |
| city        | string   | not null              |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

* index on `host_id`
* index on `longitude, latitude`

## Bookings
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| host_id     | integer  | not null, indexed     |
| booker_id   | integer  | not null, indexed     |
| spot_id     | integer  | not_null, indexed     |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

* index on `host_id, booker_id, spot_id`


## Reviews
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| spot_id     | integer  | not null, indexed     |
| parent_id   | integer  |                       |
| reviewer_id | integer  | not_null, indexed     |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

* index on `spot_id, reviewer_id`
