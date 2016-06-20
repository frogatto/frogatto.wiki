Anura's sound engine is a very simple API, which hopefully meets most modder's needs.  You don't need to do anything to 'load' sounds or any sort of boilerplate surrounding resource management.  **Playing a sound is as dead-simple as just calling `sound('mySoundFile.wav')` - that's literally it**.  It handles all the file-loading, caching ... **everything**.  There are a few tools you can use to fine-tune things, but broadly speaking, it's that simple.


#### Technical Limitations:
Our audio engine is based on SDL_Audio, and inherits a few design traits from it.  It has support for (I believe) 16 unique sounds being played at any given time, with further attempts to play additional sounds getting cut off if they're over the 16-sound count (this can be adjusted in the engine, and we're loosely considering moving to 32 or something at some point).

In addition to sound effects, it also supports a 'music channel', where we can play back a single music file - music and sound files are in the same formats, so you can use either one for whatever you'd like.  The advantage of the 'music channel' is that all audio played in it is streamed; so it plays smoothly, from disk, without the game having to pause for a moment and load the entire thing into memory.

We do support stereo, and we support channel-control where a sound can be set to separate volumes in either stereo channel.  **We do support live-panning a sound between stereo channels;** - Frogatto uses this for its ambient sounds.

#### Sound Formats:
Our audio engine allows us to play back audio files in either `wav` or `ogg` format (it will auto-detect the file format as appropriate, based on the name).  Those are the only two formats we support - we don't support MP3/M4A/etc, but since they're (basically) functionally equivalent to Ogg, we really don't care.

More notably - we cannot play back midi or MOD files, and we don't support any equivalent to 'tracked', procedural music like the old consoles used - if you need those, you're best served by mixing them down to recorded Ogg files.  The one real 'killer app' of tracked audio was doing dynamic songs, where the computer directly controlled where you were in the song, looping over certain segments, and playing other segments only once.

If you're doing something *really* sophisticated with this, you might still be able to fake it with a series of ogg files broken into chunks for each portion of the song, but it'll definitely be stretching way past the comfort zone for our engine.  For very simple usages, like doing a quick intro, and then starting a looped core of a song (or for temporarily playing a small music cue, and then resuming the existing, long song being played without restarting it, we've cooked up a few techniques in Frogatto which basically fake this by making the small music cues into 'sound files', and playing them over the background music (with the background music turned way down).

#### Functions:
###### Sound:
* `sound(string sound_file_name, decimal volume, decimal fade_in_time, [decimal, decimal] stereo)` — Plays one instance of the named sound file; it looks for these inside your module's `sound` folder; so the path starts inside that folder and doesn't have `sounds/` as a prefix.  These can be nested inside subfolders inside the sound folder.  The `volume` parameter goes from `0.0` to `1.0`.

  The first parameter is mandatory; the other three are optional.  `fade_in_time` is given in ms, and `stereo` is given in the same range as volume, with one part representing the left speaker and the other the right.


* `sound_loop(string sound_file_name, decimal volume, decimal fade_in_time, [decimal, decimal] stereo)` — Same thing as `sound()`, except it loops the sound indefinitely.  Naturally, you might, at some point, want to stop this sound from playing forever - this can be done either by the level ending (I think these will also terminate when the object they got spawned by dies).  There's a specific function to do this, too, which is `stop_sound()`.

* `stop_sound(string sound_file_name, decimal fade_out_time)` — This looks in the list of sounds that are currently playing, and if there's one that _was spawned by the object this function gets called from_, then it will stop this sound from playing.  Basically the idea here is ownership - if you create a sound, you 'own' it, and you're responsible for cleaning it up.  Because of this, we often write invisible utility objects to manage sound loop playback, so that they can stick around to let a long sound loop (like a burning ember fizzling out) dwindle away, and then clean up the sound when it's no longer audible.  **One major side-effect of ownership is that all sounds will automatically get removed when the object that spawned them, itself, is removed.**  If you need to have a sound persist, you must create a utility object to allow it to live on.

  The second, optional parameter allows you to gradually 'fade out' the sound rather than instantly terminating it.  This parameter is provided as a decimal, and instead of being expressed in Anura's `cycles`, it's expressed in seconds.  A nice formula to convert from cycles into seconds is `your_value_in_cycles/50.0`.

* `sound_pan(string sound_file_name, [decimal,decimal] stereo)` — using similar 'ownership' ideas as `stop_sound` does, this grabs the sound corresponding to the given name, and adjusts its current panning setting.

* `sound_volume(int volume)` — for this individual object, sets the 'master' volume for all sound effects (this applies only to sound effects that are "owned" by this individual object).  `volume` is an integer ranging from 0 to 127.  Note that music is exempt from this.

* `preload_sound(string id)` — when sounds in Anura are played, they're typically loaded on-demand, and then cached in memory - the danger here is that if the sound file in question is huge, this could induce a stutter/delay when it first loads in - this could be much less harmful if it was forced to happen at the start of loading the level (such as by us manually using this function in on_start_level or something), rather than happening in the middle of ongoing gameplay.  This function allows us to fetch them ahead of time, so that there's not a delay when they're actually loaded in.

###### Music:
* `music(string sound_file_name)` — loads and starts playing the sound file in question as the current, looping music track.  These have file paths that work like the `sound()` functions do, except they look in the music folder instead.

* `music(string sound_file_name, int fade_time)` — plays the given sound file in a loop after the current music track is done.  The `fade_time` on this describes a cross-fade between the two tracks, in milliseconds.

* `music_onetime(string sound_file_name)` — same as above, with a caveat; it remembers what song we were playing before, and once this new song finishes one playthrough, it switches back to looping the prior song.