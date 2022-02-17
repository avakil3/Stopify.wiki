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
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | primary key, indexed, not null |
| `album_id`      | integer       | not null, indexed              |
| `song_name`     | string        | not null, unique               |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on song id and album_id
* belongs_to: album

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

# Artists
| **column name** | **data type** |      **details**      |
|:---------------:|:-------------:|:---------------------:|
| `id`            | integer       | primary key, not null |
| `name`          | string        | not null, unique      |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* has_many: albums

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
* has_many: songs