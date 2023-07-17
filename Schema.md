# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many listings`
* `has_many reservations`
* `has_many reviews`

## `listings`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `hostId`       | bigint    | not null, indexed, foreign key |
| `name`         | string    | not null                       |
| `description`  | text      | not null                       |
| `address`      | string    | not null, unique               |
| `city`         | string    | not null, indexed              |
| `state`        | string    | not null, indexed              |
| `num_bedrooms` | integer   | not null                       |
| `num_bathroom` | integer   | not null                       |
| `price`        | float     | not null                       |
| `created at`   | datetime  | not null                       |
| `updated at`   | datetime  | not null                       |

* index on `hostId`
* index on `city`
* index on `state`
* `hostId` references `users`
* `belongs_to host`
* `has_many reservers`
* `has_many reviews`

## `reservations`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `reserverId` | bigint    | not null, indexed, foreign key |
| `listingId`  | bigint    | not null, indexed, foreign key |
| `startDate`  | datetime  | not null                       |
| `endDate`    | datetime  | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `reserverId`
* index on `listingId`
* `reserverId` references `users`
* `listingId` references `listings`
* belongs to `reserver`
* belongs to 'listings`

## `reviews`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `reviewerId` | bigint    | not null, foreign key |
| `listingId`  | bigint    | not null, foreign key |
| `body`       | text      | not null              |
| `rating`     | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `reviewerId`
* index on `listingId`
* `reviewerId` references `users`
* `listingId` references `listings`
* `belongs to reviewer`
* `belongs to listings`