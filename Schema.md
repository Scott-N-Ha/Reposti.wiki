# Database Schema

***

## `users`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

***

## `user_posts`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed, foreign key
`post_id` | integer | not null, indexed, foreign key
`post_type_id` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `author_id` references `users`
* `post_id` references `posts`
* `post_type_id` references `post_types`
* index on `author_id`

***

## `posts`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`title` | string |
`body` | text |
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Will use `ActiveStorage` for Images
* Will use `ActiveStorage` for Videos

***

## `likes`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`liker_id` | integer | not null, foreign key
`post_id` | integer | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `liker_id` references `users`
* `post_id` references `posts`