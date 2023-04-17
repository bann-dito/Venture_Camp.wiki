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
| `host_id`         | integer   | not null, indexed, foreign key |
| `name`            | string    | not null                  |         
| `description`     | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `country`         | string    | not null                  |
| `capacity`        | string    | not null                  |
| `price`           | bigint    | not null                  |
| `checkin`         | datetime  | not null, unique          |
| `checkout`        | datetime  | not null                  |
| `longitude`       | integer   | not null                  |
| `latitude`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `listings`
+ index on `host_id`
+ listing `belongs to user`
+ `has_many amenities`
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
| `checkin`         | datetime  | not null,                 |
| `checkout`         | datetime  | not null,                 |
| `num_guests`      | integer   | not null,                 |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `listing_id`
+ index on `user_id`
+ index on `host_id`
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
+ index on `listing_id`
+ index on `listing_id`
+ `belongs_to user`
+ `belongs_to host`
+ `belongs_to listing`

***

## `Activities` 🏊‍♂️ - should this be its own table or should I include this data in the listing?
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `listing_id`      | integer   | not null, foreign_key     |
| `hiking`          | string    | not null                  |         
| `biking`          | string    | not null                  |
| `rock_climbing`   | string    | not null                  |
| `fishing`         | string    | not null                  |
| `rock_climbing`   | string    | not null                  |
| `horsebacK_riding`| string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `listing_id`
+ `belongs_to listing`