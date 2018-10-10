
# Database Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`age  `           | integer   | not null, indexed
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

`phone_number `   | string    | indexed, unique
User can either login by email or phone number.

## `pins`

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`authorId `       | integer   | not null, foreign key, indexed
`description  `   | string    |

## `boards`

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

## `follows`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`followerId `     | integer   | not null, foreign key, indexed
`followeeId `     | integer   | not null, foreign key, indexed
`boardId `        | integer   | not null, foreign key, indexed

- `followerId` and `followeeId` reference `users`
- index on `[followerId, followeeId], unique: true`
- index on `followeeId`