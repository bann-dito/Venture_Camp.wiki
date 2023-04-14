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


***

## `Listings` ⛺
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


## `Bookings` 📅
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