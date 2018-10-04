
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `         | string    | indexed, unique
`phone_number `   | string    | indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

User can either login by email or phone number.

## `pins`

Pins are ideas people find and save from around the web.

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`authorId `       | integer   | not null, foreign key, indexed
`description  `   | string    |

`url  `           | string    | unique

Description can be empty.
Each Pin links back to the website it was saved from.(You don't need url to create a pin??)

## `boards`

Save Pins to boards to easily organize your ideas.

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`board_name  `    | string    | not null, indexed

## `userBoard`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`userId  `        | integer   | not null, foreign key, indexed
`boardId  `       | integer   | not null, foreign key, indexed

Jointable: A user have many boards and a board have many collaborators.

## `pinBoard`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`pinId  `         | integer   | not null, foreign key, indexed
`boardId  `       | integer   | not null, foreign key, indexed

Jointable: A pin can be on many boards and a board have many pins.

## `following`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`followerId `     | integer   | not null, foreign key, indexed
`boardId `        | integer   | not null, foreign key, indexed
