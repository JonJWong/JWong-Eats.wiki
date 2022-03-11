# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null. indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not_null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `restaurants`

| column name | data type | details                                  |
|-------------|-----------|------------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `name`        | string    | not null. indexed, unique.             |
| `address`     | string    | not null, indexed, unique              |
| `rating`      | float     |                                        |
| `menu_id`     | integer   | not_null, indexed, unique, foreign key |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

## `menus`

| column name   | data type | details                                |
|---------------|-----------|----------------------------------------|
| `id`            | integer   | not null, primary key                  |
| `restaurant_id` | integer   | not null. indexed, unique, foreign key |
| `menu_id`       | integer   | not null, indexed, unique, foreign key |
| `created_at`    | datetime  | not null                               |
| `updated_at`    | datetime  | not null                               |

## `menu-items`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `item_name`   | string    | not null. indexed, unique |
| `item_price`  | float     | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |