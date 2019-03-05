# Database Schema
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
* ``artist_id`` references ``artists``
* ``album_id`` references ``albums``
* index on ``:name``
* index on ``[:album_id, :name], unique: true``


## ``artists``
| column name | data type | details               |
|-------------|-----------|-----------------------|
| ``id``          | integer   | not null, primary key |
| ``name``        | string    | not null, indexed     |
| ``created_at``  | datetime  | not null              |
| ``updated_at``  | datetime  | not null              |
* index on ``:name, unique: true``


## ``albums``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``artist_id``   | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``artist_id`` references ``artists``
* index on ``[:artist_id, :name], unique: true``


## ``playlists``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``name``        | string    | not null, indexed              |
| ``user_id``     | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``user_id`` references ``users``
* index on ``[:user_id, :name], unique: true``

## ``playlistSongs``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``song_id``     | integer   | not null, foreign key, indexed |
| ``playlist_id`` | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``song_id`` references ``songs``
* ``playlist_id`` references ``playlists``
## ``followedPlaylists``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``user_id``     | integer   | not null, foreign key, indexed |
| ``playlist_id`` | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``user_id`` references ``users``
* ``playlist_id`` references ``playlists``
*  index on ``[:user_id, :playlist_id], unique: true`` 
## ``followedUsers``
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | not null, primary key          |
| ``follower_id`` | integer   | not null, foreign key, indexed |
| ``target_id``   | integer   | not null, foreign key, indexed |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``follower_id`` references ``users``
* ``target_id`` references ``users``
* index on ``[:follower_id, :target_id], unique: true`` 

