Welcome to the spotify_clone wiki!
## Users
| name            | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, indexed         |
| password_digest | string    |  not null                 |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
