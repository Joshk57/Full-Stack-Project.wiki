# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up form
* `PATCH /api/users/:id` - edits a user
* `DELETE /api/users/:id` - deletess a user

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
* `GET /api/users/:userId/reservations` - returns a user's reservations
* `GET /api/reservations/:id` - returns a reservation
* `POST /api/reservations` - creates a reservation
* `PATCH /api/reservations/:id` - edits a reservation
* `DELETE /api/reservations/:id` - deletes a reservation

### `reviews`
* `GET /api/listings/:listingId/reviews` - returns a listing's reviews
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review
