# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns relevant users (filtered by `data`/`params` during search)
+ `GET /api/users/:user_id` - returns user with corresponding ``id`` from ``users`` table 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `playlists`
+ `GET /api/playlists` - returns relevant playlists (filtered by `data`/`params` during search)
+ `GET /api/playlists/:id` - returns playlists
+ `POST /api/playlists` - creates a playlist
+ `PATCH /api/playlists/:id` - edit a playlist
+ `DELETE /api/playlists/:id` - remove a playlist

### `songs` 
+ `GET /api/songs` - returns relevant songs (filtered by `data`/`params` during search)


### `follows`
+ `POST /api/playlists/:playlist_id/follows` - follow a playlist
+ `DELETE /api/playlists/:playlist_id/follows` - unfollow a playlist
+ `POST /api/users/:user_id/follows` - follow a user
+ `DELETE /api/users/:user_id/follows` - unfollow a user

