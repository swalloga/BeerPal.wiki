# Database Schema

### `users`


| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `username`       | string        | not null, unique, indexed |
| `email`          | string        | not null                  |
| `name`           | string        | optional                  |
| `beer_allowance` | integer       | not null, default: 0      |
| `preferred_city` | string        | not null, default: "New York" |
| `company_name`   | string        | optional                  |
| `image_url`      | string        | optional                  |
| `password_digest`| string        | not null                  |
| `session_token`  | string        | not null, indexed, unique |
* index on email, unique: true
* index on session_token, unique true


***

### `beers`


| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null                  |
| `description`    | string        | not null                  |
| `price`          | float         | not null                  |
| `abv`            | float         | not null                  |
| `image_url`      | string        |                           |
| `bar_ids`        | array         | foreign key, indexed|
* `bar_id` references `bars`
* index on `bar_id`

***

### `bars`

| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null                  |
| `address`        | string        | not null                  |
| `latitude`       | float         | not null, default: 74.0060|
| `longitude`      | float         | not null, default: 40.7128 |
| `city_id`        | integer       | not null, foreign key, indexed|
* `city_id` references `cities`
* index on `city_id`
  
***

### `bar_beers`

| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `bar_id`         | integer       | not null, foreign key, indexed     |
| `beer_id`        | integer       | not null, foreign key, indexed     |
| `date`           | date          | not null                  |
* `bar_id` references `bars`
* `beer_id` references `beers`
* index on `beer_id` and `bar_id`
  
***

### `cities`

| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null                  |
| `latitude`       | float         | not null                  |
| `longitude`      | float         | not null                  |

***

### `reservations`

| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `user_id`        | integer       | not null, foreign key, indexed|
| `bar_beers_id`   | integer       | not null, foreign key, indexed|
| `date`           | date          | not null                  |
| `time`           | time          | not null                  |
* `user_id` references `users`
* `beer_id` references `beers`
* index on `user_id`
* index on `beer_id`

***

### `favorites` (favorite bars)

| **column name**  | **data type** | **details**               |
| ---------------- | :-----------: | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `user_id`        | integer       | not null, foreign key, indexed|
| `bar_id`         | integer       | not null, foreign key, indexed|
* `user_id` references `users`
* `bar_id` references `bars`
* index on `[:user_id, :bar_id], unique: true`
* index on `bar_id`