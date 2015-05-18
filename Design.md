#+TITLE: Design of openradio

* Glossary
  - Station - A physical location which broadcasts radio
              signals. e.g. AIR Kozhikode.
  - Channel - A signal (series of *programs*) broadcast by a Station
              on a given frequency.
  - Location - Is somewhere where we can hear the audio. This could be
    the speakers of the local laptop or maybe an actual thing to which
    we can broadcast.
  - Cut - An audio file with extra information on when to start from and when
          to terminate. This is what can get added into a Playlist.
          
* Design layers
** Manager layer
*** Responsibility
    - Creates and deletes stations/channels.
    - Handle users
*** Public API
    - class : User
      - Attributes
        - Name -> string
        - Email -> email
        - User Name -> string
        - Password -> string
        - Logged in -> Boolean
        - Keep logged in -> Boolean
    - class : Station
      - Attributes
        - Name -> string
        - Address -> string
        - Owner -> User
        - Members -> list of users
      - Public methods
        - add_member(User) -> None
        - check_membership(User) -> bool
        - remove_member(User)
    - class : Channel
      - Attributes
        - name -> string
        - freq -> string 
        - station -> Station
        - operator -> User
        - playlists -> list of Playlists
    - class : Scheduler
      - Plays a given playlist on a given outputchannel at a given
        time.
        TODO
      -  p = playlist()
         o = SoundCard()
         s = Scheduler(p, o)
         sched_id = s.schedule("13/05/2015 13:30")
         s.cancel(sched_id)
** Loader
*** Responsibility
    - Reads data from any 'Source' and converts it into an audio file which
      the rest of the program can use.
    - Abstract away the source of the clip and the format of the clip.
*** Public API
    - class : AudioFiles
      - Take a Source as input and provide an API that the player can
        use.
      - Attributes
        - source -> Source
        - tags -> list of strings  (user added tags. Not source metadata)
        - uploader -> User
      - methods
        - play(OutputChannel) : Plays the clip on the given OutputChannel
        - get_source_metadata() -> dictionary of metadata
        - add_tag(string) -> None
        - remove_tag(string) -> None
    - class : Source
      - Take a location as input and provide an API that the audio can
        use. Is not aware of the format of the data. 
      - Attributes
        - location - Depends on type of source (e.g. for Files, it
          will just be a filename)
      - methods - will be used by Clip
        - get_data() -> binary stream
** Player
*** Responsibility
    - Create and delete Playlists
    - Adds, removes and sequences cuts in a Playlist
    - Do simple edits (cropping etc.) on audio files to create Cuts.
*** Public API
    - class : Playlist
      - Hold a sequence of cuts, allow editing the sequence and play
        them back on request.
      - Attributes
        - name -> String
        - cuts -> List of Cuts
        - owner -> User
        - Date/Time of creation -> date
        - status -> String (draft, published)
        - channel -> Channel
      - Methods
        - play (OutputChannel) - > Will play the playlist on the given
          output channel
        - remove(pos) -> Removes cut at position pos
        - insert(cut, pos) - Inserts cut at position pos
        - move_up(pos, n) - Moves cut at position pos by n upwards
        - move_down(pos, n) - Moves cut at position pos by n downwards
    - class : Cut 
      - Joins between a Clip and a playlist. This is a part of the
        clip at a specific index in a specific playlist.
        - Attributes
          - audio_file -> AudioFile
          - start -> time
          - end -> time
          - playlist -> Playlist
        - methods
          - play(OutputChannel) - Plays the cut
    - class : Editor
      - Convert audio files into cuts
      - Allow simple edits like (for now) cropping.
      - Attributes
        - None
      - methods
        - crop (Clip, from, to) -> Cut
** Output
*** Responsibility
    - Plays playables on a given output channel.
*** Public API
    - class : Playable
      - Implements a play method that can be used by any object to be
        playable.
      - play expects a get_raw_audio_data method in the class
      - methods
        - play(OutputChannel) - Plays the object on the given output channel.
    - class : OutputChannel
      TODO