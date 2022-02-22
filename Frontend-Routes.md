# Frontend Routes
* `/` 
   * Homepage when logged in: discover songs, albums, new artists, and see playlists
   * when not logged in, see a sign up modal 
* `/login`
   * `SessionForm`
* `/signup` - signup
   * `SessionForm`
* `/library` - show liked albums, playlists and artists
   * `Library`
* `/search` - search and show search results
   * Search
        * `SearchSongIndexItem`
        * `SearchAlbumIndexItem`
        * `SearchArtistIndexItem`
* `/artists/:artistId` - show artist
   * `ArtistIndex`
   * `ArtistIndexItem`
   * `ArtistShowHeader`
   * `ArtistShowPlaylist`
* `/albums/:albumId` - show album
   * `AlbumIndex`
   * `AlbumIndexItem`
   * `AlbumShowHeader`
* `/playlists/:playlistID` - show playlists
   * `PlaylistIndex`
   * `PlaylistIndexItem`
   * `PlaylistShowHeader`
* `/songs/:songId` - show song
   * `SongIndex`
   * `SongIndexItem`
   * `SongShowHeader`
   * `SongShowPlaylist`
* `/liked-songs` - show liked songs
   * `LikedSongs`
   * `LikedSongsPlaylist`
   * `LikedSongsHeader`

# Modals
* Sign up
* Settings