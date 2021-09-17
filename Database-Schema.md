### `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id `             | integer   | not null, primary key     |
| `email `          | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
|` zip_code `       | string    | not null                  |
| `birthday `       | datetime  |                           |
|` password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at  `    | datetime  | not null                  |
| `updated_at `     | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `businesses`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id  `          | integer   | not null, primary key |
| `name  `        | string    | not null, indexed     |
| `address `      | string    | not null              |
|` city   `       | string    | not null              |
|` state `       | string    | not null              |
| `zipcode  `     | string    | not null              |
| `url  `         | string    | not null              |
| `phone `        | string    |                       |
| `owner_id `     | integer   | not null, indexed     |
| `price_range`   | string    |                       |
| `opening_hours` | string    |                       |
| `lat     `      | float     |                       |
| `long    `      | float     |                       |
|` created_at `   | datetime  | not null              |
|` updated_at`    | datetime  | not null              |
* `owner_id` references `users`
* index on `name`
* index on `owner_id`

### `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id   `       | integer   | not null, primary key |
| `body`        | string    | not null              |
| `author_id`   | integer   | not null, indexed     |
| `business_id` | integer   | not null, indexed     |
| `rating`      | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* `author_id` references `users`
* `business_id` references `businesses`
* index on `author_id`
* index on `business_id`

### `cuisines`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `cuisine_type` | string    | not null              |

### `business_cuisines`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `cuisine_id`  | integer   | not null, indexed     |
| `business_id` | integer   | not null, indexed     |
* joins `cuisines` and `businesses` table
* index on `cuisine_id`
* index on `business_id`