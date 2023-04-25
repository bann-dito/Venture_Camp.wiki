# Database Schema
Venture Camp will utilize a postgresql database

## `Users` 👨‍👩‍👧‍👦
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has many bookings`
+ `has many reviews`
+ `has many listings`


***

## `Listings` ⛺
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `host_id`         | integer   | not null, indexed, |
| `title`            | string    | not null                  |         
| `description`     | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `country`         | string    | not null                  |
| `capacity`        | integer   | not null                  |
| `hiking`          | boolean   | not null                  |
| `biking`          | boolean   | not null                  |
| `rock_climbing`   | boolean   | not null                  |
| `fishing`         | boolean   | not null                  |
| `horsebacK_riding`| boolean   | not null                  |
| `wifi`            | boolean   | not null                  |
| `pets`            | boolean   | not null                  |
| `toilet`          | boolean   | not null                  |
| `shower`          | boolean   | not null                  |
| `campfire`        | boolean   | not null                  |
| `price`           | float     | not null                  |
| `longitude`       | float     | not null                  |
| `latitude`        | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `host_id, foreign key `
+ listing `belongs to user`
+ `has_many activities`
+ `has_many photos`
+ `has_many reviews`
+ `has_many bookings`

***


## `Bookings` 📅
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `listing_id`      | integer   | not null, foreign key     |
| `user_id`         | integer   | not null, foreign key     |         
| `host_id`         | integer   | not null, foreign key     |
| `checkin`         | date      | not null,                 |
| `checkout`        | date      | not null,                 |
| `num_guests`      | integer   | not null,                 |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `listing_id, foreign key `
+ index on `user_id, foreign key `
+ index on `host_id, foreign key `
+ `belongs_to host`
+ `belongs_to user`
+ `belongs_to listing`


***


## `Reviews` ✏ 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `user_id`         | integer   | not null, foreign key     |
| `listing_id`      | integer   | not null, foreign key     |         
| `title`           | string    | not null                  |
| `body`            | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `reviews`
+ index on `user_id, foreign_key`
+ index on `listing_id, foreign_key`
+ `belongs_to user`
+ `belongs_to host`
+ `belongs_to listing`