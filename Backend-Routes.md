## Backend Routes

### HTML
- `GET /` - `StaticPagesController#root`

### API Endpoints

### __`users`__

- `GET /api/users` - returns user profile
- `POST /api/users` - create an account

### __`session`__

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### __`restaurants`__

- `GET /api/restaurant/id` - shows restaurant page, with info and menu

### __`cart`__

- `GET /api/cart` - shows items in cart ready to order
- `POST /api/cart/checkout` - submits order, persists to database