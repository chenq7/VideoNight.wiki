# Users

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| `id`            | integer   | not null, primary key          |
| `username`      | string    | not null, unique, indexed      |
| `email`         | string    | not null, unique, indexed      |
|`password_digest`| string    | not null                       |
| `session_token` | string    | not null, unique, indexed      |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# Videos

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| `id`            | integer   | not null, primary key          |
| `title`         | string    | not null, indexed              |
| `description`   | text      | not null                       |
| `view_count`    | integer   | not null                       |
| `author_id`     | integer   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `title`
* index on `author_id`, references `users`

# Likes

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer   | not null, foreign key, indexed |
| `likeable_id`   | integer   | not null, foreign key, indexed |
| `likeable_type` | integer   | not null                       |
| `is_liked`      | boolean   | not null                       |
| `created_at `   | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `user_id`, references `users`
* index on `likeable_id`, references `videos` or `comments` based on `likeable_type`

# Comments

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer   | not null, foreign key, indexed |
| `video_id`      | integer   | not null, foreign key, indexed |
| `body`          | text      | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `user_id`, references `users`
* index on `video_id`, references `videos`