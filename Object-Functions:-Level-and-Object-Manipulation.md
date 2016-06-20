###### Water
* `add_water(int x1, int y1, int x2, int y2, (optional)[r,g,b,a]=[70,0,0,50])` — adds water of the given color in the given rectangle.
* `add_wave(int x, int y, int xvelocity, int height, int length, int delta_height, int delta_length)` — will add a wave with the given characteristics at the surface of the water above the (x,y) point. (x,y) must be within a body of water. Waves are a visual effect only and may not display at all on slower devices.
* `remove_water(int x1, int y1, int x2, int y2)` — removes water that has the given rectangular area.

###### Currents
* `radial_current(int intensity, int radius) -> current object` — Creates a current generator with the given intensity and radius.
* `rect_current(int x, int y, int w, int h, int xvelocity, int yvelocity, int strength) -> current generator object` — creates a current generator object that has a current with the given parameters. Set the return value of this function to an object's rect_current to attach it to an object and thus place it in the level.

###### Repeating Level Segments
* `add_level_module(string lvl, int xoffset, int yoffset)` — adds the level module with the given level id at the given offset
* `remove_level_module(string lvl)` — removes the given level module

###### Grouping
* `set_group((optional)int group_id)` — sets the current object to have the given group id, or to be in no group if group_id is not given
* `group_size(level, int group_id) -> int` — gives the number of objects in the object group given by group_id

###### Object Manipulation
* `get_object(level, string label) -> object|null` — Returns the object that is present in the given level that has the given label, or null if it could not be found.
* `get_object_or_die(level, string label) -> object` — Returns the object that is present in the given level that 
* `add_object(object)` — inserts the given object into the level. The object should not currently be present in the level. The position of the object is tweaked to make sure there are no solid overlaps, however if it is not possible to reasonably place the object without a solid overlap, then the object will not be placed and the object and caller will both receive the event add_object_fail.
* `remove_object(object)` — removes the given object from the level. If there are no references to the object stored, then the object will immediately be destroyed. However it is possible to keep a reference to the object and even insert it back into the level later using add_object()

* `object(string type_id, int midpoint_x, int midpoint_y, int facing, (optional) map properties) -> object` — constructs and returns a new object. Note that the difference between this and spawn is that spawn returns a command to actually place the object in the level. object only creates the object and returns it. It may be stored for later use.
* `object_playable(string type_id, int midpoint_x, int midpoint_y, int facing, (optional) map properties) -> object` — constructs and returns a new object. Note that the difference between this and spawn is that spawn returns a command to actually place the object in the level. object_playable only creates the playble object and returns it. It may be stored for later use.
* `spawn(string type_id, int midpoint_x, int midpoint_y, int facing | {variables:values}, (optional) commands [cmd])` — Will create a new object of type given by type_id with the given midpoint and facing. Immediately after creation the object will have any commands given by cmd executed on it. You can reference the spawned object with {{{child}}} here. The child object will have the spawned event sent to it, and the parent object will have the child_spawned event sent to it. Note: A similar effect may be achieved with {{{add_object(object(…))}}}, which is useful if you want to pull out the reference to the object for something else - or insert the object from a variable.
* `spawn_player(string type_id, int midpoint_x, int midpoint_y, int facing, (optional) list of commands cmd)` — identical to spawn except that the new object is playable.

###### Solidity/Collision/Tile Checking
* `pixel_to_tile_coords(args) -> [x,y]` — Gets the tile at the pixel position given in the arguments. The positioncan either be a single list of two values suck as [x,y] or two seperate x,y co-ordinates.
* `tile_to_pixel_coords(x, y, (opt)string) -> [x,y]` — Gets the center pixel co-ordinates of a given tile co-ordinate. String can be effect the co-ordinates returned. "bounding" -> `[x,y,w,h]` Bounding rect of the tile. "center" -> `[x,y]` center co-ordinates of the tile(default)"hex" -> `[[x0,y0],[x1,y1],[x2,y2],[x3,y3],[x4,y4],[x5,y5]]` Co-ordinates of points around outside of the tile.
* `tiles_at(x, y) -> [tile_object]` — Gives a list of the tiles at the given x, y position. A tile_object has id, info, damage, friction, traction.
* `standable(level, int x, int y, (optional)int w=1, (optional) int h=1) -> boolean` — returns true iff the level contains standable space within the given (x,y,w,h) rectangle
* `solid(level, int x, int y, (optional)int w=1, (optional) int h=1, (optional) int debug=0) -> boolean` — returns true iff the level contains solid space within the given (x,y,w,h) rectangle. If 'debug' is set, then the tested area will be displayed on-screen.
* `set_solid(x1, y1, x2, y2, boolean is_solid=false)` — modifies the solidity of the level such that the rectangle given by (x1, y1, x2, y2) will have its solidity set to the value of is_solid
* `collides(object a, string area_a, object b, string area_b) -> boolean` returns true if area_a within object a collides with area_b within object b.
* `collides_with_level(object) -> boolean` — returns true if the given object collides with the level.
* `resolve_solid(object, int xdir, int ydir, int max_cycles=100)` — will attempt to move the given object in the direction indicated by xdir/ydir until the object no longer has a solid overlap. Gives up after max_cycles. If called with no arguments other than the object, will try desperately to place the object in the level.
* `move_to_standing()` — tries to move the object downwards if it's in the air, or upwards if it's in solid space, until it's standing on solid ground.

###### Level Overflow Management
* `cosmic_shift(int xoffset, int yoffset)` — adjust position of all objects and tiles in the level by the given offset

###### Camera Management
* `scroll_to(object target)` — scrolls the screen to the target object

###### Level-wide Visual FX
* `shake_screen(int x_offset, int y_offset, int x_velocity, int y_velocity)` — makes the screen camera shake
* `screen_flash(list int[4] color, (optional) list int[4] delta, int duration)` — flashes the screen the given color, and keeps the flash going for duration cycles. If delta is given, the color of the flash will be changed every cycle until the duration expires.

###### Global Player-Tracking
* `achievement(id)` — unlocks the achievement with the given id

###### Hex Tile Management
* `hex_get_random_tile(regex, (opt)count) -> hex_tile object(s)` — Generates either a single random tile or an array of count random tiles, picked from the given regular expression
* `hex_get_tile(string) -> hex_tile object` — Returns a hex tile object with the given name.
* `hex_get_tile_at(hexmap, x, y) -> hex_tile object` — Finds the hex tile at the given level co-ordinates
* `hex_location(x,y,string dir) -> [x,y]` — calculates the co-ordinates of the tile in the given direction.
* `hex_pixel_coords(x,y) -> [x,y]` — Converts a pair of pixel co-ordinates to the corresponding tile co-ordinate.

