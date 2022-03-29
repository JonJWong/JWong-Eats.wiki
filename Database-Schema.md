# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `address`         | string    | not null                  |
| `session_token`   | string    | not_null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique: true`
- index on `:session_token, unique: true`
- `has_many :transactions`

## `restaurants`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `name`         | string    | not null. indexed, unique |
| `address`      | float     | not null, indexed, unique |
| `description`  | text      |                           |
| `rating`       | float     |                           |
| `review_count` | integer   |                           |
| `price_rating` | string    |                           |
| `hours`        | string    | not null                  |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |

- `id` references `menus`
- index on `:name, unique: true`
- index on `:address, unique: true`
- index on `:menu_id, unique: true`
- `has_one :menu`
- `has_many :menu_items, through :menu`
- `has_one_attached :photo`

## `menus`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `restaurant_name` | string    | not null              |
| `restaurant_id`   | integer   | not null, foreign key |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

- `restaurant_id` references `restaurants`
- `belongs_to :restaurant`
- `has_many :menu_items`
- Join table for `restaurants` and `menu-items`

## `menu_items`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `menu_id`     | integer   | not null              |
| `item_name`   | integer   | not null, foreign key |
| `item_price`  | decimal   | not null              |
| `description` | text      |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- index on `:item_name, unique: true`
- index on `:item_price, unique: true`
- `belongs_to :menu`
- `has_one_attached :photo`

## `transactions`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `total`      | decimal   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `belongs_to :user`
- `has_many :transaction_items`

## `transaction_items`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `item_name`     | string    | not null              |
| `item_quantity` | integer   | not null              |
| `item_price`    | decimal   | not_null              |
| `order_number`  | integer   | not null, foreign key |
| `total`         | decimal   | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

- `belongs_to :order`