Welcome to the spotify_clone wiki!

| name            | data type | details                   |
|-----------------|-----------|---------------------------|
| username        | string    | not null, primary key     |
| email           | string    | not null, indexed         |
| password_digest | string    |  not null                 |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
