Besides drawing pixels on the screen via objects and tiles, frogatto has one other primary means to blit stuff to the screen, heavily inspired by historic 8/16-bit games:  the ability to blit large, repeating textures, typically used for a parallax background (such as a distant horizon).

## Using Backgrounds

Each level can only have one background;  this is specified via a top-level `background: "background_name",` tag in the level file.  This background can have two modifications applied to it in a level:  it can be given a palette-shift via `background_palette: "palette_name",` (and this can be the same as a palette used for the level objects/tiles), and it can be given a positional offset via `background_offset: [x,y],`.  The positional offset is useful for backgrounds that need to line up with tiles or objects (such as a floor that recedes into the distance), since the only alternative to make them line up would be to simultaneously shift all objects and tiles on a level.

## Defining Backgrounds

Backgrounds are defined in the `~/data/backgrounds/` folder of your module.  The name of each background's file is the name of the background when referenced in a level.  Backgrounds have a few global values (mostly colors), and otherwise are entirely defined via layers which correspond to individual graphics drawn onscreen.

### Global Values

* `bottom: "RRGGBB"` and `top` are hexadecimal color values.  If you simply set them to the same value, they result in a single flat color being applied to the furthest backdrop of your level.  If you combine them with the `height` value, then they split the backdrop color for your level into two halves an upper half, and a lower half.  We used to use this on e.g. frogatto's seaside background to provide a bright-blue flat color in the "sky area" above, and a dark blue for the "underwater area" below, stretching on forever.  However, there's a major caveat at the moment which is the reason we don't use this in frogatto:  the "height" value does not play well with adjusting the level zoom.  This is a known bug which would need to be fixed if you intend to use this in your module.
* `top` a hexadecimal color value; see `bottom`.
* `height` an integer value corresponding to level coords, denotes where the top and bottom background colors meet.  See `bottom`'s description for more info.
* `width` This is a legacy value that now does nothing.  Originally, it was "how wide, in level coords, the background is drawn." — it's been removed in version 4.


### Layer Values
Layers are drawn in order from top-to-bottom;  the topmost layers go further "back" in the image, and layers below them are drawn in front of them.

* `image: "path/image.png"` relative to the `~/images/` directory, where the image for this layer is.  One image can be reused across many layers, to slice different strips out of it.  **Optimization tip:** put all background layers from the same image next to each other in the background file, and they can all be done as a single draw operation, which is faster on many graphics cards. **Format Requirements:** images must be a power-of-two in width and height.  Width and height need not be equal.  Support for images bigger than 1024 in a given dimension may be unpredictable on some hardware.
* `xscale`: an integer, as a percent.  This defines how quickly the background layer moves compared to the camera. A value like 75 will make it move 75% as quickly, and thus appear distant.  Values greater than 100 are valid and probably only make sense with layers flagged to be in the foreground.
* `yscale`: see `xscale`.
* `xspeed`: an background layer can be made to gradually drift, of its own accord, even if the camera is still.  This is perfect for banks of clouds.
* `yspeed`: there is no `yspeed` (which would do the same thing as `xspeed`, but on the y axis).  This might have a use for a waterfall effect, or for an "elevator" level.  Fortunately this can be emulated with a large parallax object, if you really need it.
* `xoffset` a positional offset, in game coords, of what position the layer is drawn at.  This corresponds to level coordinates - an image with an xscale of 0 and an xoffset of 0 should start drawing at the level-coordinate x=0.  Note that this is modified by the `xscale` value so layers which have slower parallax movement require much higher offset values to move the same physical number of pixels onscreen.  For an `xscale` value of 100, this should directly correlate to onscreen pixels.
* `yoffset` see `xoffset`.
* `xpad` an integer value which "pads" an image with additional (virtual) transparent pixels.  An example usage of this would be a small puff of cloud on the seaside background - to make one cloud only repeat every 1000 pixels, we would otherwise need to actually make the image the cloud was drawn in a full 1000 pixels wide, have a tiny image of a cloud over on the far left side, and then have ~900 pixels of empty space.  This is obviously inefficient, and the engine allows us to space these out.
* `ypad` does not exist at the time of this writing.  It'd be quite nice to have.
* `y1` and `y2` are integers that let you select only a specific horizontal "band" of an image to be drawn in the given layer.  This allows you to put several horizontal elements (such as long, thin clouds) in a single file, in strips, and reference each strip separately in a separate layer.  There is no corresponding `x1` or `x2` value; you can't slice out vertical strips.
* `blend` is a boolean, and is a simple explicit optimization.  If a layer is the furthest back, and should be fully opaque, this lets the game omit any attempt to draw things behind it.
* `tile_upwards` by default, background layers tile in the X direction (and in fact this is impossible to override, but can in limited ways have the effects of not tiling be otherwise emulated*), but they do not tile by default in the y direction.  `tile_upwards` will make them repeat upwards - they'll start drawing in the y position the background layer is originally placed any, and at any position above that, will repeat indefinitely.  This is useful for, say, forest canopy.  This is especially useful combined with `tile_downwards` also being set to true, to simply make an object tile in the y direction like it does in the x direction.
* `tile_downwards` see `tile_upwards`.  Works in the down direction, useful for, say, repeating textures of earth and roots (to use a forest example).
* `alpha`: a decimal value (e.g. 1.0, 0.5, etc) to specify how opaque the layer should be drawn.  Fog and such can be partly opaque.


### Experimental Values
These are features we've added to backgrounds which frogatto doesn't currently use, but which may be useful to you.  Please work with us if you need them but they're not working in your copy - engine support may have been neglected and become broken for them, but might be easy to restore.

* `red`, `green`, `blue`: opengl-style vertex values to change the color of a layer multiplicatively.
* `notile`: a boolean which makes a layer not get tiled in the x direction.
* `scale`: an integer which lets you make a background layer be drawn at a larger size.  Will get truncated to a minimum of 1.
* `foreground` makes a background layer get drawn in front of all game tiles/objects, rather than behind.
* `mode` allows you to specify an alternate OpenGL blending mode, rather than the default (which is `GL_FUNC_ADD`).  The two supported values are `GL_MAX` and `GL_MIN`, and this feature is unsupported on our OpenGL ES port.
* `image_formula`:  ???


## Common Solutions
* One common desire in a side-scrolling game is to have a fairly repetitive background "until you get to a certain point", and then to have a single, large, decorative feature.  For example, you might walk along a road, and finally walk up to a large building.  Such a feature in frogatto would most easily be done with an object given a parallax offset and a distant zorder, rather than an actual background.  It could also be done with an **enormous** and carefully tuned `xpad` value.  Or possibly a `notile` value and a large `xoffset`.

* Distant, immobile objects like moons or suns can be done with extremely low `xscale` values and high `xoffset` and `xpad` values.