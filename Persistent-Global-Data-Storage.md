##### Background/Rationale
As you know from reading the rest of this wiki, all objects in Anura can store their own local variables;  however, these variables will be cleared on numerous occasions.  This leads to a serious question:  **How do I store permanent variables?**

The two major causes for variable deletion are:
 * When the player object dies and respawns, the entire level gets reset, which means all objects on it are reset either to their default, or their state when the player last saved (including the player itself).
 * When the level changes, the only thing that persists is the player object itself - everything on that prior level is reset to the default.  The only way to avoid this is for an object to manually write to some sort of permanent storage and record info about what changed about it (including, for example, whether it's permanently been removed from the level). 

We have built-in behavior for the player object, which is otherwise very helpful for building many game types, which causes this - when the player object 'dies' (whether by a deliberate trigger, or by its hitpoints depleting to zero), "the level and player object" will either be completely reset to their default state, or if a save-point is present, the state of "the level and player object" at the time the player saved, will be loaded.  This is a huge convenience for someone modding the engine, because it means you generally don't have to worry about tracking and managing data at all to have working save/load functionality - it's a default choice that's right for the vast number of things a modder will want to do.

###Tools:
##### The Player Object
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


##### Respawns Flag
There is a simple, built-in boolean variable available as a top-level property in custom objects, called  `respawns`.  As the player progresses through the game, any objects which have this set to true will record a piece of data.  Rather than storing this in some proprietary, engine-internal bit of storage, this actually just gets stored in the player object, in a field called `objects_destroyed`, which has records for each level.  If any object finds itself listed in that data structure, it'll abstain from spawning when the player returns to a level; this in effect makes it like the object was permanently acquired, and can't be picked up again (or permanently killed, and can't be fought again).

We use this for coins and other such acquirable objects in frogatto.


##### Save Games
It's been mentioned above, but for completeness' sake, it's worth covering this in detail:  By calling the `save_game()` function inside an anura object, the current state of the player and the current level will be written into a save file.

`checkpoint_game()`  does ???
