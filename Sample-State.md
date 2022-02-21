```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Aagam",
        email: "av@gmail.com"
      },
      2: {
        id: 2,
        username: "Eddie",
        email: 'eddie@gmail.com'
      }
    },
    likes: {
      1: {
        id: 1,
        likedItemId: 1,
        itemType: 'song',
        userId: 1
      }
      2: {
        id: 2,
        likedItemId: 2,
        itemType: 'song',
        userId: 2
      }
    },
    songs: {
      1: {
        id: 1,
        albumId: 1,
        songName: "Dune",
        duration: '2:00'//?
      },
      2: {
        id: 2,
        albumId: 2,
        songName: "Ghost",
        duration: '2:50' //?
      }
    },
    albums: {
      1: {
        id: 1,
        albumName: "USA",
        releaseDate: 2020,
        artistId: 1
      },
      2: {
        id: 2,
        albumName: "Duo Time",
        releaseDate: 2010,
        artistId: 2
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "Spanish Music",
        userId: 1
      },
      2: {
        id: 2,
        title: "Aagam's playlist",
        userId: 2
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'Coldplay',
        songIDs: [1]
        albumIds: [2]
      },
      2: {
        id: 2,
        name: 'Drake',
        songIDs: [2],
        albumIds: [2]
      }
    },
  errors: {
    login: ["Invalid credentials"],
    playlistForm: ["Title cannot be blank"]
  },
  ui: {
    playing: true/false,
    modal: true/false
  },
  session: { currentUserId: 1 }
}
```