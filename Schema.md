# Users

| Column Name     | Data Type | Details                 |
|:----------------|:---------:|:-----------------------:|
| id              | integer   | not null, primary key   |
| username        | string    | not null, unqiue        |
| email           | string    | not null, unqiue        |
| password_digest | string    | not null                |
| session_token   | string    | not null, unqiue        |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

