## `users`
| column name     | type     | details               |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary key |
| firstname       | string   | not null              |
| lastname        | string   | not null              |
| email           | string   | not_null              |
| zip             | integer  | not null              |
| password_digest | string   | not null              |
| session_token   | string   | not null              |
| created_at      | datetime | not null              |
| updated_at      | datetime | not null              |

* index on `email, unique: true`
* index on `session_token, unique: true`

## spots
| column name  | integer  | details               |
|--------------|----------|-----------------------|
| id           | integer  | not null, primary key |
| host_id      | integer  | not null, foreign key |
| title        | string   | not null              |
| moon         | string   | not null              |
| lng          | float    | not null, indexed     |
| lat          | float    | not null, indexed     |
| planet       | string   | not null              |
| description  | text     | not null              |
| structure    | string   | not null              |
| capacity     | integer  | not null              |
| min_stay     | integer  | not null              |
| price        | integer  | not null              |
| booked_dates | date     | not null              |
| created_at   | datetime | not null              |
| updated_at   | datetime | not null              |

* index on `host_id`
* index on `longitude, latitude`

## amenities
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| item        | string   | not null              |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |


## activities
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| title       | string   | not null              |
| description | text     | not null, indexed     |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

## structures
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| type        | string   | not null              |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |


## bookings
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| host_id     | integer  | not null, foreign key |
| booker_id   | integer  | not null, foreign key |
| spot_id     | integer  | not_null, foreign key |
| price       | integer  | not_null              |
| guests      | integer  | not_null              |
| start_date  | date     | not_null              |
| end_date    | date     | not_null              |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

* index on `host_id, booker_id, spot_id`


## reviews
| column name | integer  | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| host_id     | integer  | not_null, indexed     |
| spot_id     | integer  | not null, indexed     |
| reviewer_id | integer  | not_null, indexed     |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

* index on `spot_id, reviewer_id, parent_id`

joins table for amenities/activities with spots?

