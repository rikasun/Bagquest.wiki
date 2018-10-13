
# Database Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `         | string    | not null, indexed, unique
`username  `      | string    | indexed, unique
`age  `           | integer   | not null, indexed
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

## `pins`

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id `      | integer   | not null, foreign key, indexed
`description  `   | string    |
`url  `           | string    |

## `boards`

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id `      | integer   | not null, foreign key, indexed
`board_name  `    | string    | not null, indexed

## `userBoard`

column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `        | integer   | not null, foreign key, indexed
`board_id  `       | integer   | not null, foreign key, indexed

## `pinBoard`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`pin_id  `         | integer   | not null, foreign key, indexed
`board_id  `       | integer   | not null, foreign key, indexed

## `follows`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`follower_id `     | integer   | not null, foreign key, indexed
`followee_id `     | integer   | not null, foreign key, indexed
`board_id `        | integer   | not null, foreign key, indexed

- `follower_id` and `followee_id` reference `users`
- index on `[follower_id, followee_id], unique: true`
- index on `followee_id`