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
| `host_id`         | string    | not null, indexed, foreign key |
| `name`            | string    | not null                  |         
| `description`     | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `country          | string    | not null                  |
| `capacity`        | string    | not null                  |
| `price`           | string    | not null                  |
| `checkin`         | string    | not null, unique          |
| `checkout`        | string    | not null                  |
| `longitude`       | string    | not null                  |
| `latitude`        | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `listings`, `host_id`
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
| `listing_id'      | string    | not null, foreign key     |
| 'user_id'         | string    | not null, foreign key     |         
| 'host_id'         | string    | not null, foreign key     |
| 'checkin`         | datetime  | not null, indexed, unique |
| 'num_guests`      | datetime  | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ 
+
+
+


***


## `Reviews` ✏ 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
|         | string    | not null, indexed, unique |
|          | string    | not null, indexed, unique |         
|         | string    | not null                  |
|         | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


***

## `Activities` 🏊‍♂️ - should this be its own table or should I include this data in the listing?
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
|         | string    | not null, indexed, unique |
|          | string    | not null, indexed, unique |         
|         | string    | not null                  |
|         | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


***


## `Photos` 📸
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
|         | string    | not null, indexed, unique |
|          | string    | not null, indexed, unique |         
|         | string    | not null                  |
|         | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |