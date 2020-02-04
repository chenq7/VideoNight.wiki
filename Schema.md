# Users

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| id              | integer   | not null, primary key          |
| username        | string    | not null, unqiue, indexed      |
| email           | string    | not null, unqiue, indexed      |
| password_digest | string    | not null                       |
| session_token   | string    | not null, unqiue, indexed      |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

# Videos

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| id              | integer   | not null, primary key          |
| title           | string    | not null, indexed              |
| description     | text      | not null                       |
| view_count      | integer   | not null                       |
| creator_id      | integer   | not null, foreign key, indexed |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

# Likes

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, foreign key, indexed |
| video_id        | integer   | not null, foreign key, indexed |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

# Comments

| Column Name     | Data Type | Details                        |
|:----------------|:----------|:-------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, foreign key, indexed |
| video_id        | integer   | not null, foreign key, indexed |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |