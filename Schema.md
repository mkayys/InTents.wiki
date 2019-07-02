## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` spots
* `has_many` bookings
* `has_many` reviews

## `spots`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `location_name`     | string    | not null                       |
| `address`           | string    | not null                       |
| `city_name`         | string    | not null                       |
| `zipcode`           | integer   | not null                       |
| `about`             | text      | not null                       |
| `price`             | float     | not null                       |
| `host_id`           | integer   | not null, foreign key, indexed |
| `availability`      | boolean   | not null, default: true        |
| `longitude`         | float     |                                |
| `latitude`          | float     |                                |
| `max_guests`        | integer   | not null                       |
| `check_in`          | string    | not null                       |
| `check_out`         | string    | not null                       |
| `cancellation`      | string    |                                |
| `on_arrival`        | string    |                                |
| `min_nights`        | integer   | not null                       |
| `parking`           | boolean   | not null, default: false       |
| `toilets`           | boolean   | not null, default: false       |
| `pull_through_site` | boolean   | not null, default: false       |
| `campfire`          | boolean   | not null, default: false       |
| `pet`               | boolean   | not null, default: false       |
| `hookups`           | boolean   | not null, default: false       |
| `potable_water`     | boolean   | not null, default: false       |
| `showers`           | boolean   | not null, default: false       |
| `picnic_table`      | boolean   | not null, default: false       |
| `bins`              | boolean   | not null, default: false       |

* `host_id` references `users`
* index on `host_id`
* `availability, default: true`
* `belongs_to` user
* `has_many` bookings
* `has_many` reviews

## `bookings`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `guest_id`      | integer   | not null, foreign key, indexed |
| `check_in_date` | date      | not null                       |
| `check_out_date`| date      | not null                       |
| `spot_id`       | integer   | not null, foreign key, indexed |
| `num_guests`    | integer   | not null                       |

* `guest_id` references `users`
* `spot_id` references `spot`
* `belongs_to` user
* `belongs_to` spot

## `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `guest_id`  | integer   | not null, foreign key, indexed |
| `spot_id`   | integer   | not null, foreign key, indexed |
| `body`      | text      | not null                       |

* `guest_id` references `users`
* `booking_id` references `booking`
* `belongs_to` user
* `belongs_to` spot

## `activities`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `biking`           | boolean   | not null, default: false       |
| `hiking`           | boolean   | not null, default: false       |
| `horseback_riding` | boolean   | not null, default: false       |
| `climbing`         | boolean   | not null, default: false       |
| `wildlife_watching`| boolean   | not null, default: false       |


## `spot_activities`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| ``             | boolean   | not null, default: false       |
| `hiking`           | boolean   | not null, default: false       |
| `horseback_riding` | boolean   | not null, default: false       |
| `climbing`         | boolean   | not null, default: false       |
| `wildlife_watching`| boolean   | not null, default: false       |

