## Frontend Routes

- `Root`
  - `App`
    - `Navbar`
    - (main component determined by route)
    - `Footer`
    - `Play Bar`

Routes

- `/`
  - `LandingPage`
    - `Header`
    - `SongIndex`
- `/signup`
  - `UserForm`
- `/login`
  - `SessionForm`
- `/:username`
  - `UserPage`
    - `UserHeader`
    - `UserSongIndex`
- `/:username/:song_title`
  - `SongPage`
    - `SongHeader`
    - `CommentForm`
    - `CommentIndex`
- `/upload`
  - `SongUploadForm`
