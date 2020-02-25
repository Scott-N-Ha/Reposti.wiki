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
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `author_id` references `users`
* `post_id` references `posts`
* index on `author_id`

***

## `posts`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`post_type_id` | integer | not null
`title` | string |
`body` | text |
`reblogged` | boolean | not null
`reblogged_id` | integer | 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Will use `ActiveStorage` for Images
* Will use `ActiveStorage` for Videos
* `post_type_id` references `post_types`

***

## `likes`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`liker_id` | integer | not null, indexed, foreign key
`post_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `liker_id` references `users`
* `post_id` references `posts`

***

## `follows`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`follower_id` | integer | not null, indexed, foreign key
`followee_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `follower_id` references `users`
* `followee_id` references `users`
* index on `followee_id`

***

## `post_types`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`name` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

***

## `captions`

Column Name | Data Type | Details
----------- |:---------:| -------:
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`post_id` | integer | not null, foreign key
`caption` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `post_id` references `posts`