   
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user info (preferred city, name, etc)

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - logout

### `beers`
* `GET /api/beers` - returns relevant beers/bars based on city
* `GET /api/beers/search` - returns beers/bars by search query

### `reservations`
* `GET /api/reservations`- returns all previous reservations made by current user
* `POST /api/reservations` - create reservation
* `PATCH /api/reservations/:id` - edit reservation
* `DELETE /api/reservations/:id` - delete reservation

### `favorites`
* `GET /api/favorites` - returns all favorite bars by current user
* `POST /api/favorites` - favorite a bar
* `DELETE /api/favorites/:id` - unfavorite bar

***
  ### Frontend Routes
* `/` - main page, logged in
* `/login`
* `/signup`
* `/account` - user profile page
* `/history` - user reservation history page
* `/favorites` - user favorites page
* `/closed` - bar closed, logged in (bonus)
