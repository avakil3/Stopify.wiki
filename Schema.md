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

# Songs
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | primary key, indexed not null |
| `album_id`      | integer       | not null                      |
| `song_name`     | string        | not null, unique              |
| `created_at`    | datetime      | not null                      |
| `updated_at`    | datetime      | not null                      |
* index on song id

# Playlists
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `title`         | string        | not null, unique      |
| `user_id`       | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| updated_at      | datetime      | not null              |
* index on user_id foreign key

# Liked Items
# Artists
# Albums
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `album_name`    | string        | not null              |
| `release_date`  | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |