http://openradio.org/
  - GET - Homepage

http://openradio.org/users/
  - GET - Register a new user

http://openradio.org/user/identifier
  - GET - User information
  - POST - Update user information

http://openradio.org/stations/
  - GET - List of all stations
  - POST - Create a new station

http://openradio.org/station/identifier
  - GET - Information about a station (including lists of channels etc.)
  - POST - Update the station (edit)

http://openradio.org/channels/
  - GET - List of channels (including clips on the channel)
  - POST - Add a new channel

http://openradio.org/channel/identifier
  - GET - Information about a channel (list of clips, schedule etc.)
  - POST - Update the channel (edit)

http://openradio.org/audio_files/
  - GET - List of clips in the system
  - POST - Add a new clip

http://openradio.org/audio_file/identifier
  - GET - Get information about a clip
  - POST - Update the clip (change duration etc.)

http://openradio.org/playlists/
  - GET - List of all playlists
  - POST - Add a new playlist

http://openradio.org/playlist/identifier
  - GET - Get information about a playlist
  - POST - Edit the playlist

These are the main URLs. There will be a few smaller URLs which will come up during work
(e.g. http://openradio.org/logout to logout) which is okay. We'll worry
about those when they come up.

We can also use query strings to narrow things if we need. For example,
if we want all playlists for a station say, air_kozhikode, we can use

http://openradio.org/playlists?station=air_kozhikode

The basic idea is that /playlists returns playlists on GET. Query
strings[1] (the stuff that comes after the ?) can be used to narrow
the search etc.