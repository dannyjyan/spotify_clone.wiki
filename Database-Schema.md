Welcome to the spotify_clone wiki!
## ``users``
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``username``        | string    | not null, unique          |
| ``email``           | string    | not null, indexed         |
| ``password_digest`` | string    |  not null                 |
| ``session_token``   | string    | not null, indexed, unique |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |
* index on ``username, unique: true``
* index on ``session_token, unique: true``
## ``songs``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``year``        | integer   |  not null                      |
| ``artist_id``   | integer   | not null, foreign key, indexed |
| ``album_id``    | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
## ``artists``
| column name | data type | details               |
|-------------|-----------|-----------------------|
| ``id``          | integer   | not null, primary key |
| ``name``        | string    | not null, indexed     |
| ``created_at``  | datetime  | not null              |
| ``updated_at``  | datetime  | not null              |
## ``albums``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``artist_id``   | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
## ``playlists``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``user_id``     | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
## ``playlistSongs``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``song_id``     | integer   | not null, foreign key, indexed |
| ``playlist_id`` | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
## ``followedPlaylists``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``user_id``     | integer   | not null, foreign key, indexed |
| ``playlist_id`` | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
## ``friendedUsers``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``friender_id`` | integer   | not null, foreign key, indexed |
| ``friendee_id`` | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
