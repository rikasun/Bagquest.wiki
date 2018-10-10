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

+ `GET /api/pins` - returns all pins on homepage

+ `GET /api/pins/:id` - returns a pin

+ `POST /api/pins` - creates a pin

+ `PATCH /api/pins/:id` - edit a pin

+ `DELETE /api/pins/:id` - remove a pin

### `boards`

+ `GET /api/boards` - returns all boards

+ `GET /api/boards/:id` - returns a board

+ `POST /api/boards` - creates a board

+ `PATCH /api/boards/:id` - edit a board

+ `DELETE /api/boards/:id` - remove a board(including all its pins)

### `follows`

+ `POST /api/follows` - creates a following relationship

+ `DELETE /api/follows/:id` - remove a following relationship

### `userBoards`

+ `POST /api/userBoards` - create a user-board relationship
    - add a new user to an existing board 
    - creates a new board for an existing user 

+ `DELETE /api/userBoards/:id` - delete a user-board relationship
    - remove a user off a board(including user's pins)
    - remove a board off a user(including pins on it)
 

### `pinBoards`

+ `POST /api/pinBoards` - creates a new pin for an existing board 
   
+ `DELETE /api/pinBoards/:id`  - remove a pin off a board
   
   