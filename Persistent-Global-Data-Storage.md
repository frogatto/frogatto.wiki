As you know from reading the rest of this wiki, all objects in Anura can store their own local variables;  however, these variables will be cleared when the player object dies and respawns, which leads to a serious question:  **How do I store persistent variables?**

##### Background/Rationale
We have built-in behavior for the player object, which is otherwise very helpful for building many game types, which causes this - when the player object 'dies' (whether by a deliberate trigger, or by its hitpoints depleting to zero), "the level and player object" will either be completely reset to their default state, or if a save-point is present, the state of "the level and player object" at the time the player saved, will be loaded.  This is a huge convenience for someone modding the engine, because it means you generally don't have to worry about tracking and managing data at all to have working save/load functionality - it's a default choice that's right for the vast number of things a modder will want to do.

But we need something more for a few rare things:

##### Save Games
It's been covered above, but for completeness' sake, it's worth covering this:  By calling the `save_game()` function inside an anura object, the current state of the player and the current level will be written into a save file.

`checkpoint_game()`  does ???

