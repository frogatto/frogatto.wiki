## Background/Rationale
As you know from reading the rest of this wiki, all objects in Anura can store their own local variables;  however, these variables will be cleared on numerous occasions.  This leads to a serious question:  **How do I store permanent variables?**

The two major causes for variable deletion are:
 * When the player object dies and respawns, the entire level gets reset, which means all objects on it are reset either to their default, or their state when the player last saved (including the player itself).
 * When the level changes, the only thing that persists is the player object itself - everything on that prior level is reset to the default.  The only way to avoid this is for an object to manually write to some sort of permanent storage and record info about what changed about it (including, for example, whether it's permanently been removed from the level). 

This is the one downside of what's otherwise a major convenience we offer to modders.  **We have built-in behavior for the player object, so that when it 'dies', the level you're on gets completely reset.**  (This is intelligently set up to either mean "going back to how it was at the most recent save" or if there wasn't a save, going all the way back to vanilla/default version of the level, as you designed it in the editor, with all the monsters in their original positions, etc.)  Since we're also designed so that all levels are completely reloaded from their default state every time you leave them and come back, this means that when you go back to a save (whether it's on the current level, or some earlier level), the whole universe of the game is reset to how it was when you made that save.

The upside of this is huge - as long as you're okay with that being how progress gets tracked, you get it - and complete save/load functionality, **for free**.  This is how many, many games work, and you can get this without any special effort on your part.

The one downside is if you want to deviate from that (if you want to have some facts/progress get recorded even when the player dies), you'll need to read this document and understand how it works, and how to work around it.


----------------
## The Player Object
The player object itself progresses between levels, and carries its own state between them - i.e. if you finish a hypothetical "Level #1" with 2/3 of your hitpoints, and start on "Level #2", you'll still have 2/3 of your hitpoints.  This extends to **all** state stored in the player object, not just built-in values like hitpoints, which means that you can store any arbitrary data in the player.  You can store records of quests and stuff the player has done, but a more important nuance is **you can store data about other objects**.

You can store anything you want to in the player - this means that complex records can be stored describing what conversations the player has had with other NPCs.  In Frogatto, we've used this to write our own set of custom library functions in the `player_controlled` prototype, such as `store_event()` and `get_stored_event()` - these are totally modder-provided, rather than being part of the engine.

In its most wild usage, you can store entire gameplay objects and even levels inside the player object.  We use this in Frogatto as a way of swapping out the player object without destroying the state that's been built up inside it.  We write a function to spawn a new player - in this case, rather than being a small, anthropomorphic frog, it's a not a 'videogame protagonist' at all; since 'player objects' are merely those objects which control the camera and do stuff in response to player input, we do our menus on the titlescreen by having the menu itself secretly be a player object.  When we spawn it, we stow away the "Frogatto the protagonist" object as a variable inside it, and then when the menu is finished, we plop this stored-Frogatto back into the game.

This was as simple as:
```
spawn_player('menu_selector', 0, 0, 1, [set(child.stored_player, level.player)])
```
With the assumption that our totally arbitrary `menu_selector` object would then, later, have code to spawn the player object when it was all done.  This code would look like:
```
on_ready_to_start_game: "[add_object(stored_player), teleport('the-name-of-my-first-level.cfg','','instant')]",
```
(Note that either `add_object` or `spawn_player` are valid choices in either of these cases)


## Respawns Flag
There is a simple, built-in boolean variable available as a top-level property in custom objects, called  `respawns`.  As the player progresses through the game, any objects which have this set to true will record a piece of data.  Rather than storing this in some proprietary, engine-internal bit of storage, this actually just gets stored in the player object, in a field called `objects_destroyed`, which has records for each level.  If any object finds itself listed in that data structure, it'll abstain from spawning when the player returns to a level; this in effect makes it like the object was permanently acquired, and can't be picked up again (or permanently killed, and can't be fought again).

We use this for coins and other such acquirable objects in Frogatto - it's currently used in our `item_acquirable.cfg` prototype.


## Save Games
It's been mentioned above, but for completeness' sake, it's worth covering this in detail:

##### Save/Load Functions
 * `save_game()` will write the current state of the player and the current level into a save file.  Saved games are assumed to go into a specific slot; by setting `set_save_slot(int slot_number)`, you can control which slots the save data will be written into.  **Note that `save_game()` has no parameters - you can *only* control which save slot you're using by explicitly calling the function to set the save slot.**

   Note also that if you're doing things a bit differently than Frogatto does (in Frogatto, we set the save slot right when you first start a playthrough, and never ask you about it again), and are instead prompting the user every time they want to save, with a menu where you select from a list of slots to save to, you may need to do something special.  You might need to separate the command `set_save_slot(1)` and `save_game()` with a semicolon.  The semicolon will allow the results of `set_save_slot(1)` to take effect before `save_game()` is run, allowing it to actually write to the slot you intend it to.

 * `checkpoint_game()` does something quite similar, but with one key difference:  it does not write the saved game to disk.  Any other functional differences that come out of checkpoints-versus-saved-to-disk games are a matter of your code, inside the `on_load` and `on_load_checkpoint` events - nothing else should influence this.

 * `get_save_document()` will give you access to the FFL data for a saved game.  This is for getting metadata, **not** for loading the game and starting it up.  This is what you'd use on a screen that lists which saved games are present.

 * `load_game(string transition, int slot_number)` will load the game from a particular slot.  Note that both arguments to this function are optional; if no transition is provided, it will default to the circular 'iris' transition, and if no slot number is provided, it will use the current slot (which defaults to 1).

##### Save/Load Events
We have a series of events that fire when the game "starts" - we've got several, and they're set up to cover all the different situations of loading, so that you can have behavior that fires on all possible start conditions (via on_create), or behavior that only fires on certain types of start.  There are three primary "start conditions" the player can be in:
 * They can enter a level by walking/teleporting into it (without loading from either a save or checkpoint)
 * They can launch a level by launching the game from the desktop - such as going to the titlescreen.
 * They can start a level by loading the level from a saved game.
 * They can start a level by respawning from a checkpoint.

| Event Name               |  Entering Level           | Launching Game on Level   |  Loading from Checkpoint    | Loading from Save       |
|--------------------------|---------------------------|---------------------------|-----------------------------|-------------------------|
| `on_load`                |                           |  :ballot_box_with_check:  |                             | :ballot_box_with_check: |
| `on_load_checkpoint`     |                           |                           | :ballot_box_with_check:     |                         |
| `on_start_level`         |  :ballot_box_with_check:  |  :ballot_box_with_check:  | :ballot_box_with_check:     |                         |
| `on_enter_level`         |  :ballot_box_with_check:  |                           | :ballot_box_with_check:     | :ballot_box_with_check: |
| `on_create`              |                           |  :ballot_box_with_check:  | :ballot_box_with_check:     | :ballot_box_with_check: |


## Globals
There is a global data structure, which can store any child elements in it (just a key->value store).  This will store objects across player deaths, but **not** across sessions; if you reboot Frogatto, this data value will have been deleted.

Writing to this is as simple as:
```
set(globals.temporary_message, 'you started playing on ${get_system_time()}')  
```
Reading is even simpler:
```
globals.temporary_message
```

## Registry
The registry structure works a lot like the globals structure, but is permanent across launches.  It's useful for permanently storing something like the high score a player has earned, if you're doing a simple arcade game.  This will actually get written to the user's preferences.cfg file.

Usage for writing is in the form:
```
set(registry.level_one_high_score, level.player.score),
```
Usage for reading is in the form:
```
registry.level_one_high_score
```


###### Example Usage
We combined both the global storage, and the registry, to write messages to the screen in Frogatto's old Arcade mode.  We wrote to it with this (note that 'Wild New Wonder' was the name of the level - each separate arcade level had their own copy of this code):
```
set(globals.arcade_msg, [~You got ${level.player.score} points in the Wild New Wonder!~,
				~The high score is ${registry.arcade_wild_new_wonder_high_score} points.~])
```
We then had one of Frogatto's `text_controller` objects (an object which draws text on the screen) read this value and print it to the screen.  This object would be present on the 'hub' level for the arcade challenges, so it'd fire this code every time the player finished playing an arcade level (since it would return them immediately to the arcade hub).  It's worth pointing out that we'd return the player to said arcade hub by running `checkpoint_game()` in a timer on that level, and then making sure to never save or checkpoint the game during the arcade levels.
```
			"on_start_level": "if(globals.arcade_msg and globals.arcade_msg[0],
	                   [set(txt, (string <- globals.arcade_msg[0])),
					    set(globals.arcade_msg, [null, globals.arcade_msg[1]])])",
```


## JSON Document-Writing API
We also have a rudimentary ability to write out data as arbitrary JSON files - this is somewhat limited; the data must point to serializable data and custom objects **cannot** be serialized to JSON files like this.  But if you're storing data structures that are made up of FFL primitives, without any references to custom_objects inside them, this could be the perfect solution for your needs (and this could amount to quite potent/meaningful stuff, such as the full move-history for a TBS strategy game playthrough).

There are two accessor functions here:
```
get_document(string filename, [string] flags)
write_document(string filename, object data_to_be_written, [string] flags)
```

For example usage:
```
get_document('filename.cfg', ['null_on_failure', 'user_preferences_dir', 'uncached'])
write_document('filename.cfg', data, ['game_dir'])
```

The flags argument for get_document is any combination of:
 * `null_on_failure` makes the command return null if it fails to read a file (perhaps due to the file not existing), instead of making the game assert (which will of course immediately force the program to seemingly crash).  You only want to use this on files you may-or-may-not-have created, with accompanying logic expecting that - if you're trying to use this to read game-data files that are part of the standard distribution, an assert probably makes more sense.
 * `uncached` this makes it so that the file will always be loaded fresh, from disk, every time you call this function.  If this flag isn't passed, the normal behavior of the engine will be to load the file once, and then rely on the in-memory copy every subsequent time you `get_document` this particular file.  You generally don't want to use this unless you're planning to modify this file in an external editor - note that this cache **will** automatically invalidate (i.e. reload the new changes) if you use our `write_document` command, so external editors are really the only reason to use this.
 * `user_preferences_dir` selects the folder you're going to read/write from; it chooses the folder that all of the user's saved games and preferences files normally get written to (along with any downloaded module files).  **By default, this function will instead read from the core `game_dir` folders that make up the data for your module** - the standard distribution of your game (i.e. the one `images/` `data/` `sounds/` and all that go in).  We first created this function to read from there, and later found that it would be useful to read from the prefs directory as well.


The flags argument for write_document has only one possible value:
 * `game_dir` selects the folder you're going to read/write from; it changes it to allow you to overwrite the core game-data files for your module using this command.  By default, this command would only write to the `user_preferences_dir`, as described in the `get_document()` flags up above.  Yeah - the default values for both of these functions are flipped, which is a bit of a wart in our API, but it's fairly harmless as far as such things go, as long as you're aware of it.

   Generally speaking, there's only one reason you'd want to use `game_dir` as your target - if you're building an editor to actually **modify your own map/data/etc** files; like a map or stats editor for your game.  If you're doing save files or any sort of 'user' data for your game, you almost certainly want to instead leave this argument alone, so that any writing of files goes to your `user_preferences_dir` instead.