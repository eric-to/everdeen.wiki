# Backend Routes

## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
  * `POST /api/users` - sign up

### `portfolios`
  * `GET /api/portfolios` - returns all of the current user's portfolios

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `transactions`
  * `GET /api/transactions` - returns all of the current user's transactions
  * `GET /api/transactions/:id` - returns a specific transaction
  * `POST /api/transactions` - adds transaction

### `watches`
  * `GET /api/watches` - returns all stocks watched by a user
  * `POST /api/watches` - adds stock to user's watchlist
  * `DELETE /api/watches/:id` - removes stock from user's watchlist