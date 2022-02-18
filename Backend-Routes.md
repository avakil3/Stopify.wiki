# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`

## Users
* `GET /api/users` - returns user info including playlists, liked songs, liked albums, etc.
* `POST /api/users` - sign up a new user

## Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Songs
* `GET /api/songs` - returns all songs 
* `GET /api/song/:id` - returns the song

## Playlists
* `GET /api/playlists` - return user playlists
* `GET /api/:playlist/:id` - returns the playlist's songs
* `POST /api/playlists` - creates a new playlist
* `DELETE /api/playlist` - removes a playlist and its songs

## Playlist Songs - JOINS Table
* `POST /api/playlist_songs/` - add song to a particular playlist
* `DELETE /api/playlist_song/:id` - removes a song from a playlist

## Albums
* `GET /api/albums` - returns all available albums
* `GET /api/album/:id` - returns the selected album and its songs

## Artists
* `GET /api/artist/:id` - returns albums/songs from selected artist
* `GET /api/artists` - returns a list of artists filtered by data/params

## Likes
* `POST /api/song/:song_id/likes` - like a song
* `DELETE /api/song/:song_id/likes` - unlike a song
* `POST /api/album/:album_id/likes` - like an album
* `DELETE /api/album/:album_id/likes` - unlike an album
* `POST /api/artist/:artist_id/likes` - like an artist
* `DELETE /api/artist/:artist_id/likes` - unlike an artist