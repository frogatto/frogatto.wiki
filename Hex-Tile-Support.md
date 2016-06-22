###### Hex Tile Management
Anura has been adapted to display hexagonal tiles, similar to those seen in [Battle for Wesnoth](http://www.wesnoth.org/), a hex-based Tactical Strategy game written by the same core team that developed Anura and Frogatto.

**Hex Tiles are not a separate _mode_ in Anura**; rather they're an additional set of graphical layers that can optionally be blitted to a level (as, indeed, are Frogatto-style 2d tiles; which can be entirely left null, allowing you to make games which completely omit the feature).  They're present in a `level` object as a list of `hex_map` children.  These can either be present within the file at the time of 

The following functions give you various tools to work with them - most importantly being tools to convert x/y pixel space to hex tile space.  These allow critical operations like extracting draw positions from hex tiles (hex space -> pixel space), or extracting "which hex the user clicked on" based on the current mouse position (pixel space -> hex space).

* `hex_get_random_tile(regex, (opt)count) -> hex_tile object(s)` — Generates either a single random tile or an array of count random tiles, picked from the given regular expression
* `hex_get_tile(string) -> hex_tile object` — Returns a hex tile object with the given name.
* `hex_get_tile_at(hexmap, x, y) -> hex_tile object` — Finds the hex tile at the given level co-ordinates
* `hex_location(x,y,string dir) -> [x,y]` — calculates the co-ordinates of the tile in the given direction.
* `hex_pixel_coords(x,y) -> [x,y]` — Converts a pair of pixel co-ordinates to the corresponding tile co-ordinate.

