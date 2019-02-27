# State Shape
question: is it ok to have friendsId, playlistId inside of users (etc)  
q: All keys within the values in the state are accessible in the schema?
---
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'Danny',
        email: 'danny.yan@gmail.com'
        }
      2: {
        id: 2,
        name: 'Katie',
        email: 'katie@gmail.com'
        }
    },
    songs: {
      1: {
        id: 1,
        title: 'Sound of Walking Away',
        year: '2017'
        artistId: 1,
        albumId: 1,
      },
    },
    artists: {
      1: {
        id: 1,
        name: 'Illenium',
      }
    }
    playlists: {
      1: {
        id: 1,
        name: 'Chill EDM',
        userId: '1',
      }
    }
    playlistSongs: {
      1: {
        id: 1,
        songId: '1',
        userId: '1',
      }
    }
    followedPlaylists: {
      1: {
        id: 1,
        userId: '2',
        playlistId: '1',
      }
    }
    followedUsers: {
      1: {
        id: 1,
        followerId: '2',
        targetId: '1',
      }
    }
  }
  session: { 
    currentUserId: 2
  }
  errors: { 
    login: ["Incorrect Username/password"]
  }
  ui: {
    loading: true/false
    playlistFormModal: true/false
  } 
}

```
---
