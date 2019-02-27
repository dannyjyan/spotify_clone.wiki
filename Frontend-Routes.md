Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes will render content between the `NavBar` and the `Footer`

+ `/`
  + `Splash`
+ `/browse`
  + `PlaylistComponent`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/playlists`
  + `PlaylistComponent`
+ `/playlists/:playlistId` 
  + `SongComponent`
+ `/users/:userId`
  + `UserComponent`
+ `/search`
  + `SongComponent`
