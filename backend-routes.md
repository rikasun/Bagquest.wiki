# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

+ `GET /api/users/:id` - returns user profile

+ `POST /api/users` - sign up


### `session`

+ `POST /api/session` - log in

+ `DELETE /api/session` - log out

### `pins`

+ `GET /api/pins` - returns all pins

+ `GET /api/pins/:id` - returns a pin

+ `POST /api/pins` - creates a pin

+ `PATCH /api/pins/:id` - edit a pin

+ `DELETE /api/pins/:id` - remove a pin

### `boards`

+ `GET /api/boards` - returns all boards

+ `GET /api/boards/:id` - returns a board

+ `POST /api/boards` - creates a board

+ `PATCH /api/boards/:id` - edit a board

+ `DELETE /api/boards/:id` - remove a board

### `follows`