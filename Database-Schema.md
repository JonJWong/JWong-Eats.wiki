# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `address`         | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not_null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`

## `restaurants`

| column name | data type | details                                  |
|-------------|-----------|------------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `name`        | string    | not null, indexed, unique              |
| `address`     | string    | not null, indexed, unique              |
| `rating`      | float     |                                        |
| `menu_id`     | integer   | not_null, indexed, unique, foreign key |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

- `menu_id` references `menus`
- index on `name: unique: true`
- index on `address: unique: true`
- index on `menu_id: unique: true`
- `has_one: menu_id`

## `menus`

| column name   | data type | details                                |
|---------------|-----------|----------------------------------------|
| `id`            | integer   | not null, primary key                  |
| `restaurant_id` | integer   | not null, indexed, unique, foreign key |
| `menu_id`       | integer   | not null, indexed, unique, foreign key |
| `created_at`    | datetime  | not null                               |
| `updated_at`    | datetime  | not null                               |

- index on `restaurant_id: unique: true`
- index on `menu_id: unique: true`
- `menu_id` references `menu-items`
- `restaurant_id` references `restaurants`
- `belongs_to restaurant`
- `belongs_to menu-items`
- Join table for `restaurants` and `menu-items`

## `menu_items`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `item_name`   | string    | not null, indexed, unique |
| `item_price`  | float     | not null, indexed, unique |
| `menu_id`     | integer   | not null, foreign key     |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- index on `item_name: unique: true`
- index on `item_price: unique: true`
- `belongs_to restaurant`