In this we specify the design of the OpenRadio with the different modules and the API relation among the modules. In the primary design we keep 4 different modules with each sharing an API between them and having a set responsibility


####Manager module
The manager module has the responsibility of Station and Channel creation and its operations
It includes, 
*  Class Station with a create() and a delete()
*  Class Channel with a create() and a delete()

The Manager API provides Channels.

####Loader Module
The Loader module has the responsibility of loading files from different locations in various formats, although in the current phase we use only mp3 format and load these from local disks only. We have kept this a separate module with the future scaling in mind and also to keep the API simple.
The functions include
*  load() to load files.

The Loader API provides mp3 along with its encoded metadata and also returns a custom "categorize_metadata" used to categorize the various audio files( eg. ads, signature tracks, songs etc..)

####Player Module
The Player Module does all the major operations. It has the responsibility of categorising, searching, playlist creation, crop.
The functions include 
  *  get() to get files.
  *  categorize() to categorize the files.
  *  search() to search through files for artist, title, year etc.
  *  crop() to crop the mp3 with desired starting and ending points. 
  *  Playlist class with
    +    create() to create a playlist 
    +    playback() to playback a playlist
    +    edit() to edit a playlist
    +    delete() to delete a playlist

The Player API provides the Playlist.

####Scheduler Module
The Scheduler Module has the responsibility of scheduling and broadcasting the playlist.
The functions include
*  schedule() to schedule playlist it to a specific time 
*  broadcast() to broadcast the scheduled playlist to a specific device or play in the browser.