Welcome to the openradio wiki!

This is a project on developing a web integrated software for running a radio station, being done by Anto Jose, Alen Thomas and Afzal Shahul Hameed as part of a Mentoring Program for junior programmers conducted by Mr. Noufal Ibrahim at his institute The Lycaeum (http://thelycaeum.in/).

The language is Python and is being developed with the help of the Django framework. 

Below are the initial requirements gathered, from the angle of an end-user using the software online:

1. Join (as a station).

2. Add audio clips (only from the disk and only in mp3 format for now)
  - In various categories with specific set of metadata associated.
  - Option to add a new category/ disable the default ones. Option to specify the metadata that should be associated to the new ones/ cut out the existing ones. 

3. Create playlists with the added clips
  - In a specific order.
  - Single clip can appear multiple times.
  - Option to add a clip partially by specifying the start part and end part, a specification each for every single slot.

4. Option to playback and edit a created program

5. Broadcast a program/schedule it for a later time.

For Future Implementation:

1. Programs that can be scheduled for specific day/days of a week at specific time/times.

2. Playlists will be created under programs being allocated to different instances of broadcasts.

3. The option of creating and broadcasting playlists independently will not be removed. It will stay.

If need arrives:

1. Option to have multiple channels under a station.