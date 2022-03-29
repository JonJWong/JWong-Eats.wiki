## Backend Routes

### HTML
- `GET /` - `StaticPagesController#root`

### API Endpoints

### __`users`__

- `GET /api/users/:userId` - returns user profile
- `POST /api/users` - create an account
- `PATCH /api/users/:userId` - update user info

### __`session`__

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### __`restaurants`__

- `GET /api/restaurants` - get all restaurants
- `GET /api/restaurant/:restaurantId` - shows restaurant page, with info and menu

### __`transactions`__

- `POST /api/transactions` - submits order, persists to database