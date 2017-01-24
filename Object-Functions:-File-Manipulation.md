* `get_all_files_under_dir(path)` — Returns a list of all the files in and under the given directory
* `get_document(string filename)` — Return a reference to the given JSON document. Compliments `set_document(string, data)`.
* `get_files_in_dir(path)` — Returns a list of the files in the given directory
has the given label. The engine will throw an error and halt if the object can't be found.
* `write_document(string, map)` — String is a file name, and map is a standard FFL map of data. Writes the data to a file. The string should not be a path. Can be retrieved with `get_document(string)`.

#### Examples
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