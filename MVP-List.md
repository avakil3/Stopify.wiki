# MVP List
## 1. Hosting on Heroku (0.5 days)
## 2. Landing Page & User Authentication (2 days)
* Landing page from navigating to the root route will differ between logged in and logged out users
* Users can sign up for new accounts, sign in to existing accounts, or log in through a demo account which gives full access
* Sign up will require that the user provide an email address, profile name, and password. 
* If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.
* Users will be restricted from all features until they are logged in either through their own account or the demo account 
* Logged in users will go to a landing page which displays recommended artists, new albums / song releases, and user playlists
* Logged out users will see a simple landing page that includes buttons for Sign Up and Log In

## 3. Music Playback (2 days)
* Users can choose a song and listen to it using the music player. Alternatively, users can shuffle a playlist.
* Key playback components will include: 
    1. play/pause button
    2. next/back button
    3. music scroll bar to control music timing
    4. volume control bar
    5. repeat song button
    6. shuffle playlist button
    7. like song button

## 4. Playlists (2 days)
* CRUD feature where users can create, read, update and delete custom playlists
* Users can view, edit, or delete songs that were added to the playlist. They can create / delete new playlists as they like.
* The playlist page will have buttons to start default playback or shuffle the playlist songs

## 5. Likes (2 days)
* Logged in users will be able to like playlists, albums, or artists, which will appear under their 'Your Library' page
* Users will have access to a 'Liked Songs' page which includes all songs for which the user clicked the like button
* Items will be ordered from newest to oldest based on the date/time the item was liked by the user

## 6. Search Bar (3 days)
* Users can search for song names, albums, or playlist names
* Once the user starts typing, search results should instantly populate
* Search result songs should play in the music player once clicked on

## 7. Production README (0.5 days)

## Bonus Features
* Add playback queue functionality
* Add a user profile
