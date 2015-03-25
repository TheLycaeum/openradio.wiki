The basic Feature set of the open-radio
- Create station identity. 
- Create channels for the station. 
- Sequence audio cuts (pieces of songs) and create a program for 
  transmission. 
- Searching through audio cuts by Film name and various other fields. 
- Categorize audio tracks 
- Saving/Load playlist along with metadata (user, time etc.) 
- Sources for audio files (At present this only implements reading from disk). 
- Scheduling (sched module or Django scheduler) playlists (date + time) 
- Support only mp3s for now but it should be extensible for the future to include more file types. 
- Playback control (used to manage the playlist before broadcast) 
- Verify playlist 
- Finally, "broadcast"