# Users
| **column name**   | **data type** | **details**                        |
|-------------------|---------------|------------------------------------|
| `id`              | integer       | primary key, not null              |
| `email`           | string        | not null, indexed, present, unique |
| `username`        | string        | not null, indexed, present, unique |
| `session_token`   | string        | not null, present, unique          |
| `password_digest` | string        | not null, present                  |
| `created_at`      | datetime      | not null                           |
| `updated_at`      | datetime      | not null                           |
* index on username and email
* `has_many`: playlists (referencing user_id and playlist_id foreign key)

# Songs
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | primary key, indexed, not null |
| `album_id`      | integer       | not null, indexed              |
| `song_name`     | string        | not null, unique               |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on song id and album_id
* `belongs_to`: album (referencing album_id foreign key)
* `has_many`: playlist_likes

# Playlists
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `name`          | string        | not null, unique      |
| `user_id`       | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| updated_at      | datetime      | not null              |
* index on user_id foreign key
* `has_one`: owner (referencing user_id foreign key)

# Playlist_Songs
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `playlist_id`   | integer       | not null, indexed     |
| `song_id`       | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* Will house foreign key entries to track which songs are in which playlist
* Playlist_id will reference the playlists table and song_id will reference the songs table 

# Liked Items
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `liked_item_id` | integer       | not null, indexed     |
| `item_type`     | string        | not null              |
| `user_id`       | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on liked_item_id, unique: true
* index on user_id, unique: true
* liked_item_id represents a foreign key for the song, artist, or album that was liked
* user_id is a foreign key referencing the owner of the like from the Users table

# Artists
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `name`          | string        | not null, unique      |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* `has_many`: albums (referencing artist_id foreign key Albums table)

# Albums
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `album_name`    | string        | not null              |
| `artist_id`     | integer       | not null, indexed     |
| `release_date`  | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on artist_id foreign key
* `has_many`: songs (referencing id from the Songs table)
* artist_id represents a foreign key to the Artist table