## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datatime  | not null                  |
| `updated_at`     | datatime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `spots`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `location_name`| string    | not null                       |
| `address`      | string    | not null                       |
| `description`  | text      | not null                       |
| `price`        | float     | not null                       |
| `host_id`      | integer   | not null, foreign key, indexed |
| `availability` | boolean   | not null, default: true        |
| `created_at`   | datatime  | not null                       |
| `updated_at`   | datatime  | not null                       |

* `host_id` references `users`
* index on `host_id`
* `availability, default: true`

## `bookings`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `guest_id`      | integer   | not null, foreign key, indexed |
| `check_in_date` | date      | not null                       |
| `check_out_date`| date      | not null                       |
| `spot_id`       | integer   | not null, foreign key, indexed |
| `price`         | float     | not null                       |
| `num_guests`    | integer   | not null                       |
| `created_at`    | datatime  | not null                       |
| `updated_at`    | datatime  | not null                       |

* `guest_id` references `users`
* `spot_id` references `spot`

## `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `guest_id`  | integer   | not null, foreign key, indexed |
| `booking_id`| integer   | not null, foreign key, indexed |
| `body`      | text      | not null                       |
| `created_at`| datatime  | not null                       |
| `updated_at`| datatime  | not null                       |

* `guest_id` references `users`
* `booking_id` references `booking`
