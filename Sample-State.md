```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "deepdishpizza",
        song_ids: [1, 2]
      },
      2: {
        id: 2,
        username: 'spongeRobert'
      }
    },
    songs: {
      1: {
        id: 1,
        title: 'tikka masala',
        artist_id: 1,
        comment_ids: [1, 2]
      },
      2: {
        id: 2,
        title: 'olive your love',
        artist_id: 1,
        comment_ids: [4, 10, 14]
      }
    },
    comments: {
      1: {
        id: 1,
        body: 'nice groove!',
        author_id: 2,
        song_id: 1
      },
      2: {
        id: 2,
        body: 'still needs a little work',
        author_id: 1,
        song_id: 1
      }
    }
  },
  ui: {
    errors: {
      login: ["Invalid username or password"],
      signup: ["Password must be at least 6 characters"],
      songUpload: ["File type not supported"]
    }
  },
  session: { currentUserId: 1 }
}
```
