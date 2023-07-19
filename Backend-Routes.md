# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up form
* `PATCH /api/users/:id` - edit a user
* `DELETE /api/users/:id` - delete a user

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `listings`
* `GET /api/listings` - returns all listings
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edits a listing
* `DELETE /api/listings/:id` - deletes a listing

### `reservations`
* 

### `reviews`
