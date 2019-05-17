# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user info 
+ `POST /api/users` - sign up user

### `songs`
+ `GET /api/users/:id/songs` - returns songs created by user with id == :id
+ `POST /api/users/:id/songs` - adds a song
+ `GET /api/songs/:song_id` - returns song info
+ `PATCH /api/songs/:id` - edit a song
+ `DELETE /api/songs/:id` - remove a song

### `comments`
+ `GET /api/songs/:song_id/comments` - returns all comments associated with particular song
+ `POST /api/songs/:song_id/comments` - creates a comment
+ `DELETE /api/comments/:comment_id` - removes a comment

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

Might include 'PATCH' method for comments allowing comment editing
