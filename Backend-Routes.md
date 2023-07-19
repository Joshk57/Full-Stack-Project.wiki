# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `POST /api/users` - sign up form
* `GET /api/users/:id` - returns a user
* `PATCH /api/users/:id` - edit a user
* `DELETE /api/users/:id` - delete a user

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - login
