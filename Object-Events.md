Objects in Frogatto receive events based on certain conditions, which they can handle using an event handler.  Events are easily one of the single most important concepts in frogatto - they, and the [[FFL|A-Gentle-Introduction-to-Frogatto-Formula-Language]] code inside them handle virtually all of the controls and game logic.  Events typically are triggered in one of a few ways; either some game state automatically triggers them (such as two objects colliding, or an object being created), some periodic timer fires an event (such as `on_process`, or `on_timer`), or objects can explicitly fire events at themselves or another object via the `fire_event()` function.  This page documents all the events that objects can receive and when they receive them.  The vast majority of events will only be fired once their target object is active, although there are exceptions to this rule (such as `on_start_level`) - this means most events fired at a sleeping/inactive object will wait in a queue and be executed once the object is activated again.  Typically, "being active" means an object needs to be on-screen, but it's also possible to set flags that make an object always active, or that make objects activate within a wide margin of the screen.

Some events have arguments. In non-strict mode, these are automatically inserted into scope. In strict mode, they are accessed through the `arg` variable. For example, in `on_click`, you could get the position of the mouse with `[arg.mouse_x, arg.mouse_y]`.

For an example of a basic event, in an object `on_create="debug('hi')"` prints 'hi' to screen when the object it is in is created. The code `debug('hi')`, between the double-quotes, is just an example; you can put any FFL you want in there. 

## Events



##### Periodic Events
* **`on_process`**: One of the two most-useful events - this is triggered every "cycle" (1/50 of a second), if an object is active.  Unlike the similar `on_draw` event, this will fire even if the game skips frames for performance (that is, when the game starts skipping frames, it only skips drawing - it still calculates object behavior during those skipped frames.  If you have stuff that's _purely_ visual, putting it in `on_draw` would be a manual optimization hint.). 
* **`on_process`_(xxx)``**: Triggered at the start of an active object's processing cycle if its current animation is '`xxx`' 
* **`on_timer`**: Triggered at the start of every n processing cycles for an active object. n is given by the object's timer_frequency attribute. 
* **`on_draw`**: Triggered during every cycle, nominally when an object is drawn.  Naively, one might expect this to be identical to `on_process`; the key difference is that this is not fired during skipped frames (which would get skipped during heavy processing), whereas on_process is always fired even for skipped frames.  Another big usage of this is that unlike `on_process`, the `level.camera_position` variable is updated to be correct by the time `on_draw` is fired; if you need to keep an object's position in synch with the camera, this is the event to do it in - on_process would have a frame's worth of lag.




##### Creation events
* **`on_start_level`**: Triggered when the level starts its first cycle. Triggered for all objects in the level whether they are active or not. Not executed when loading a save. Not executed on spawned objects.  This should generally be avoided for object setup, in favor of on_create, because if for some reason an object is not present on the first cycle of a level (perhaps being spawned a frame late for some reason), it will not receive this event.
* **`on_create`**: Triggered the cycle an object is created; for objects that are pre-placed on a level this works rather like on_start_level, except without the problematic need to be present on the level's first cycle.  For objects that would be inactive, this will fire, execute its behavior, and then the object will go inactive.  This event is generally ideal for object setup.  This fires both for new levels, and spawning an object, but not for existing objects when loading a save.
* **`on_first_cycle`**: Differs from on_create in that it fires the moment an object is first _active_.  If an object is on the other side of a level, this will not execute until you walk over and cause the object to activate by it coming on-screen. 
* **`on_load`**: Differs from on_first_cycle in that whilst it similarly fires on new levels and being spawned, unlike them it does fire when an object is loaded from a save file (but _not_ when reloading at checkpoints).  This is useful for re-creating things that are not saved like ambient sound loops.  (Typically such behavior should only be in on_load.) 
* **`on_done_create`**: Triggered immediately after create. 
* **`on_become_active`**: Triggered when an object becomes active after a period of inactivity. 
* **`on_child_spawned`**: Args: `parent`, `child`. Triggered when an object successfully spawns a child object.  **Note:**  this is only fired in response to `spawn()`, not in response to `add_object()` or other means of creating an object.
* **`on_spawned`**: Args: `spawner`, `child`. Triggered when an object is successfully spawned.  **Note:**  this is only fired in response to `spawn()`, not in response to `add_object()` or other means of creating an object.  Unlike on_create, this has the special property of being fired immediately on the same frame as the spawn() function is called, and this will work recursively if it, in turn, spawns another child - all of them will immediately appear on the same frame.  Thus, this is the event to use to set up 'trees' of related objects, such as platforms and ropes.  Also unlike on_create, this offers convenient access to the parent.




##### Destruction events
* **`on_die`**: Triggered when an object's hitpoints are reduced to 0 or less, or when die() is called on the object. Not called when an object is removed using remove_object(). 
* **`on_being_removed`**: Triggered when an object is being removed from the level, not just by death as with on_die.




##### Animation Change Events
* **`on_enter_anim`**: Triggered when the object enters a new animation 
* **`on_enter`_(xxx)_`anim`**: Triggered when the object enters the animation '`xxx`' 
* **`on_end_anim`**: Triggered when the object reaches the end of an animation. Only triggered if the object naturally reaches the end of an animation rather than terminating it early. 
* **`on_end`_(xxx)_`anim`**: Triggered when the object reaches the end of '`xxx`' animation. 
* **`on_leave_anim`**: Triggered when the object leaves an animation for any reason. 
* **`on_leave`_(xxx)_`anim`**: Triggered when the objects leaves animation '`xxx`' for any reason. 




##### Collision/Damage Events
* **`on_surface_damage`**: Triggered when the object is standing on a tile that causes damage.
* **`on_collide_object_(xxx)`**: Triggered when the named area (xxx) collides with another area of the same name.
* **`on_collide_level`**: Triggered when an object's non-solid area collides with part of a tile. 
* **`on_collide_head`**: Args: `area`, `collide_with`, `collide_with_area`. Triggered when the top of an object's solid area collides with a solid part of the level or another solid object. 
* **`on_collide_feet`**: Args: `area`, `collide_with`, `collide_with_area`. Triggered when the bottom of an object's solid area collides with a solid part of the level or another solid object. 
* **`on_collide_side`**: Args: `area`, `collide_with`, `collide_with_area`. Triggered when the side of an object's solid area collides with a solid part of the level or another solid object. 
* **`on_collide_damage`**: Args: `surface_damage`. Triggered when an object collides with a tile that does damage. 
* **`on_stuck`**: Triggered when an object is 'stuck' in a small pit without its feet able to touch the ground. 
* **`on_jumped_on`**: Args: `jumped_on_by`. Triggered when an object is jumped on by another object. 
* **`on_enter_water`**: Triggered when an active object that wasn't previously in water enters water. 
* **`on_exit_water`**: Triggered when an active object that was in water exists the water.




##### Keyboard/Input Events
* **`on_interact`**: Triggered when the player interacts with the object. 

* **`on_begin_dialog`**: Triggered whenever a dialog begins. 
* **`on_ctrl`_(xxx)``**: Triggered when a control key is pressed. `xxx` = (left/right/up/down/jump/attack/tongue)
* **`on_end_ctrl`_(xxx)``**: Triggered when a control key stops being pressed. 




##### Mouse Events
* **`on_mouse_(xxx)`**: Args: `mouse_x`, `mouse_y`, `mouse_index`, `mouse_button`. Triggered by mouse buttons being pressed/released or mouse motion over an active object at the mouse location. mouse_x, mouse_y are the current level x and y locations.  mouse_index is a number, most useful in the case of touchscreen devices where every finger touch is a different mouse.  mouse_button is a the mouse button being pressed, left=1, middle=2, right=3, mouse wheel up=4, mouse wheel down=5, 6&7 are side buttons if the mouse supports them. mouse_button is not passed to the on_mouse_move event. Note that all args need to be accessed through the `arg` variable in strict mode, eg, `mouse_index` is referenced by `arg.mouse_index`. 
* **`on_click`**: Args: `mouse_x`, `mouse_y`, `mouse_index`, `mouse_button`. Click event passed to the item at the top of the z-order when items are stacked together.  The order of testing is z-order, then sub-z-order, then the item with the highest midpoint value of the z-order and sub-z-order are the same for multiple items.  See `on_mouse_(xxx)` for a discussion regarding the arguments passed to the handler. 
* **`on_mouse_(xxx)`**: Args: `mouse_x`, `mouse_y`, `mouse_index`, `mouse_button`, `handled`. Triggered by mouse buttons being pressed/released and mouse motion.  The full set of names is on_mouse_up*, on_mouse_down*, on_mouse_move*.  These events are given to *every* object on a level, though the expectation is that the number of objects actually implementing handlers would be small. The arguments to the function are interpreted in the same way as for the `on_mouse_(xxx)` handlers.  The exception being the handled parameter which indicates that there was an active object under the mouse position that got the message first. 
* **`on_drag`**: as in on_mouse_* Fired when the object is dragged. 
* **`on_drag_end`**: as in on_mouse_* See on_drag.
* **`on_drag_start`**: as in on_mouse_* See on_drag.




##### Editor events
* **`on_editor_added`**: Fired when an object is added, in the editor. 
* **`on_editor_removed`**: See on_editor_added. 
* **`on_editor_changed_variable`**: Ran when an editor variable has been changed. This event's effects are non-transitory, unlike most other events. This event is only fired in the editor view.
* **`on_editor_changing_variable`**: Ran right before an editor variable is changed. See on_editor_changed_variable for more info.
* **`on_level_tiles_refreshed`**: Triggered in the editor, when level tiles and their solidity are recalculated. This should be used by objects that use set_solid() to modify the normal solidity of a level to re-apply whatever changes they want to make. 
* **`on_type_updated`**: Triggered when an object is reloaded in the live editor or with the command-line option `--reload-modified-objects`. This is useful for instantiated classes, where the reloading of the base class normally does not reload the instantiated class. For example, the grey gazer instantiates the motion_distort class with `construct('motion_distort', {obj:me, squash:false})`. If we wanted the motion distortion to reset to 'no distort' when the base class was reloaded, we could use on_type_updated to do so. 




##### Error-handling Events
* **`on_change_solid_dimensions_fail`**: Args: `collide_with`. Triggered when an attempt is made to change an object's solid dimensions, but this would cause a collision. 
* **`on_add_object_fail`**: Triggered when an attempt is made to add an object but it can't be added due to there being no room and causing a solid collision. 
* **`on_change_animation_failure`**: Args: `previous_animation`. Triggered when an attempt is made to change an object's animation but the new animation has different solid area and would cause a collision. 
