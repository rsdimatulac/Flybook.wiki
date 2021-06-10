[[/images/Flybook.png|Database Schema]]

# **Database Schema**

### `users`

| column name       | data type      | details                   |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `firstname`       | string(50)     | not null                  |
| `lastname`        | string(50)     | not null                  |
| `email`           | string(50)     | not null, unique          |
| `birthday`        | date           | not null                  |
| `hashed_password` | string binary  | not null                  |
| `profile_src`     | string(500)    |                           |
| `cover_src`       | string(500)    |                           |
| `bio`             | text           |                           |
| `location`        | string(50)     |                           |
| `school`          | string(50)     |                           |
| `work`            | string(50)     |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

- A `user` **hasMany** `posts`
- A `user` **hasMany** `comments`
- A `user` **hasMany** `likes`
- A `user` **hasMany** `friends`
- A `user` **hasMany** `friend_requests`

### `posts`

| column name      | data type       | details                  |
|------------------|-----------------|--------------------------|
| `id`             | integer         | not null, primary key    |
| `user_id`        | integer         | not null                 |
| `wall_id`        | integer         | not null                 |
| `body`           | text            | not null                 |
| `photo_src`      | string(500)     |                          | 
| `created_at`     | datetime        | not null                 |
| `updated_at`     | datetime        | not null                 |

- `user_id` references `users(id)`
- `wall_id` references `users(id)`
- A `post` **belongsTo** a `user`
- A `post` **hasMany** `comments`
- A `post` **hasMany** `likes`

### `comments`

| column name      | data type       | details                  |
|------------------|-----------------|--------------------------|
| `id`             | integer         | not null, primary key    |
| `user_id`        | integer         | not null                 |
| `post_id`        | integer         | not null                 |
| `body`           | text            | not null                 |
| `created_at`     | datetime        | not null                 |
| `updated_at`     | datetime        | not null                 |

- `user_id` references `users(id)`
- `post_id` references `posts(id)`
- A `comment` **belongsTo** a `user`
- A `comment` **belongsTo** a `post`
- A `comment` **hasMany** `likes`

## `likes`

| column name      | data type       | details                    |
|------------------|-----------------|----------------------------|
| `id`             | integer         | not null, primary key      |
| `user_id`        | integer         | not null                   |
| `post_id`        | integer         | not null                   |
| `comment_id`     | integer         | not null                   |
| `like_type`      | string(10)      | not null, default post     |
| `created_at`     | datetime        | not null                   |
| `updated_at`     | datetime        | not null                   |

- `user_id` references `users(id)`
- `post_id` references `posts(id)`
- `comment_id` references `comments(id)`
- A `like` **belongsTo** a `user`
- A `like` **belongsTo** a `post`
- A `like` **belongsTo** a `comment`

### `friends`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_a`       | integer   | not null                       |
| `user_b`       | integer   | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `user_a` references `users(id)`
- `user_b` references `users(id)`

### `friend_requests`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `sender_id`    | integer   | not null                       |
| `receiver_id`  | integer   | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `sender_id` references `users(id)`
- `receiver_id` references `users(id)`