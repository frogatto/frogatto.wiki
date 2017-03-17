Anura has a very simple file API, with some very nice conveniences backing it — we've got a pair of functions to read and write files, and then we've got two functions to list the contents of directories.  There's no "write" counter-part to the directory-reading functions, since if you need to write to multiple files, you can just map over a list of strings (such as one you've built from those `get_all_files…` functions) and call `write_document()` repeatedly.

**Our file API is suitable both for writing 'player files' like save files and preferences, but is also suitable for actually writing your own data editor.**  An ambitious modder could write their own entire level editor using this API (in fact, our team member, DDR, has done this for the Anura title Cube Trains).

Note that if you want to **create** a directory, simply attempting to write a file to a non-existent directory will create the directory to contain it.  We don't currently have anything to cull empty directories.  Also — although we've got tools to easily **empty** files, we have no tools, currently, to **delete** them.

### Directory Examination
* `get_all_files_under_dir(path)` — Returns a list of all the files in and under the given directory
* `get_files_in_dir(path)` — Returns a list of the files in the given directory

### File Manipulation
#### Reading a file
* `get_document(string path, [enum] settings )` — This will load a file, and return a reference to the JSON document represented by that file.  What this means is that you as a modder will receive a simple data structure that's just what's inside the file - however, behind the scenes, the engine maintains a bit of magic about the actual on-disk file.

  It will cache any future accesses to the file at that path, so that if multiple objects are accessing the same file, it will only hit the disk once.  Furthermore, if there are changes to this file which the engine is aware of, this object will immediately update **without any intervention on your part** (currently this only includes someone using `write_document()` to edit the file, but it's conceivable in the future that someone could add support for hooking up to OS-level file-watching APIs).


  > ##### In other words:
  > This means that if you've got some settings file you're writing to - let's say you're writing an RPG, and using a data file to track the character info (such as the character's name and such), and the player decides to rename their character, you don't have to broadcast some command to the whole game to update every place that uses the player's name.

  > Instead, you just `get_document(whatever).player_name` wherever you want to use the name, and every single one of those will change in memory when your player changes the name (which you would do with `write_document()` - there's a decent example of that later in this document).

  ###### Parameters:
  * `path` is a string.  It's just a standard file path; the main thing to note being that it's relative to the game data directory (i.e. the one the `.exe` is in, and/or the one the resources folder inside the `.app` file).  You can't use `../` or other commands to read outside of it.
      
      The purpose of this is to keep the game pretty tightly sandboxed for the usual safety reasons.  That said — there's a pretty strong rationale to want one separate folder for player-created data; since you'll usually want to treat the "shipped-with-the-game" data as a write-only "mint-edition" copy, you probably want to segregate any save-games or preferences the player wants to write into their own directory *somewhere else*, so that you've got a lot of extra safety about accidentally overwriting anything from the real game.
      
      We provide access to one special "user preferences" directory to do this - this is plopped in whatever the OS-appropriate directory is (for example on macs, this will go in a folder named after your module, inside `~/Library/Application Support`).

      The only real rationale for directly modifying the actual *game data* itself is if you're writing your own editor for some of it, to help create your game.
      

      
   * `settings` is a list of enums; we only support a couple of very specific options.  These include:
     * `enum user_preferences_dir` — this points you at that 'user preferences' directory I mentioned earlier, rather than the folder the `.exe` is in.
     * `enum null_on_failure` — Rather than throwing an assert if the file is not present, this makes the game provide `null`.  This probably is something you want to only use for optional files, or user-created data.
     * `enum uncached` -- Will do a full read of the file every time it is called without any caching. This should only be used if you think file changes are unlikely and will be much less efficient.
     * `enum json` -- Assumes the file is a strict JSON file. Will not do any pre-processing on it. Is slightly more efficient.
   
     **Historical Note:** you may find some older code where `settings` was provided as a list of similarly-named strings, rather than enums.  This is deprecated, please don't use it.

#### Writing a file
* `write_document(string path, map data)` — This is the complement to `get_document` — it has the same parameters, and the same rules (so we'll skip repeating them), the main exception being that `data` obviously has to be a new parameter if we're going to have any payload to write.

    `data` is a standard FFL map of data. This means it's something like `{ hitpoints: 20 }` — if you provided that, you'd get a file with that written inside it.

## Examples
Here's an example (loosely based on the Anura game, Argentum Age) of a really nice trick you can use for common needs.  Most often when you're working on a game and you need to save things, you have to break apart the acts of saving and loading into big, explicit steps you go through; big chunks of boilerplated procedural code you have to step through every time you want to load something.  However - thanks to a number of the nice facilities FFL and Anura have, you can actually put the commands to load/save data right in the same place you declare your local properties.  **For all intents and purposes, it's almost as easy as setting a flag** (albeit better, because you've got full control over how the data gets loaded).

This lets you declare a regular old property (nothing special - just any old regular "run of the mill" variable you can set), but they add a special tweak to make it load/save to disk instead of just from memory.  By declaring a setter for it, and a special init function, these change it so that instead of being given a default (and stored *only* in RAM), this instead customizes it so that when it's first loaded, it loads from a file instead of just using a default, and when it's written to, it both writes itself to RAM (the `set(_data, value)` part), and also simultaneously writes itself to disk (the `write_document('campaign-quest-progress.cfg', value)` part).

All that this particular data object is, is a list of key-value `{string->int}` pairs, but this approach could handle any data object of any complexity.

```
    campaign_quest_progress: {
        init: "{string->int}<- get_document('campaign-quest-progress.cfg', [enum null_on_failure, enum user_preferences_dir]) or {}",
        set: "[set(_data, value), write_document('campaign-quest-progress.cfg', value)]",
        type: "{string->int}",
    },
```

Here's another similar example:

```
	myserializedvar: {
	    get: "get_document('blah.cfg', [enum user_preferences_dir])",
	    set: "write_document('blah.cfg', value)",
	    variable: false,
	}
```

```
myserializedvar: {
    type: "{string->int}",
    init: "{string->int} <- get_document('blah.cfg', [enum user_preferences_dir])",
    change: "write_document('blah.cfg', _data)",
}
```

