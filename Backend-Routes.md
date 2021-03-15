## HTML


## API Endpoints 

### `session`

* `POST /api/session` - logs a user in
* `DELETE /api/session` - log a user out

### `users`

* `GET /api/users/:id` - returns user information for user profile page
* `POST /api/users` - creates a new user
* `PATCH /api/users` - edits a user profile

### `parks`

* `GET /api/parks/:id` - returns information for a park page

### `hikes`

* `GET /api/hikes/:id` - returns information for a hike page
* `GET /api/parks/:park_id/hikes` - returns information for relevant hikes belonging to a given park

### `reviews`

* `GET /api/users/:user_id/reviews` - returns relevant reviews associated with a user for user profile
* `GET /api/hikes/:hike_id/reviews` - returns relevant reviews associated with a hike for a hike page
* `POST /api/reviews` - creates a new review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review

### `photos`

* `GET /api/users/:user_id/photos` - returns relevant photos associated with a user for user profile
* `GET /api/hikes/:hike_id/photos` - returns relevant photos associated with a hike for a hike page
* `CREATE /api/phootos` - create photos
