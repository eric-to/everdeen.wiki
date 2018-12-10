# Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## Balances

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null. indexed, foreign_key |
| `balance`         | float     | not null
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `Transactions`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null. indexed, foreign_key |
| `stock_symbol`    | string    | not null, indexed              |
| `num_shares`      | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ index on `stock_symbol`

## `Watches`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null. indexed, foreign_key |
| `stock_symbol`    | string    | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ index on `stock_symbol`