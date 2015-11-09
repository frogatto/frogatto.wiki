**A common desire in sprite-based games is to attach one sprite to another; to make one object appear to be attached to another object**; for example, a turret appearing to be mounted on a tank.  The key rationale behind this, rather than merging the two into one image, is that the two can animate and behave independently, and this can save enormous amounts of labor-intensive animation (in the case of the tank; the turret could be freely rotated, independent of the vehicle). 

Anura accomplishes this with a tool we call **Relative Positioning**.

This is an opt-in feature which is only used when you need it; whether you opt-in or not, all objects inside Anura also have an absolute position, which is given in level coordinates (a cartesian x/y plane, which goes both negative and positive, and doesn't have any special significance for the origin point besides it happening to be valued `0,0`).  The absolute position gets set and read via the standard positioning variables such as `x`, `y`, `mid_x`, `x2`, etc.

***

### Prior Ad-hoc solutions
Prior to having a built-in system to handle Relative Positioning, we would connect objects to each other by manually setting their (absolute) position every frame - we would maintain a reference to the object we wanted to be connected to, and run `on_process="set(x, creator.x)"` every frame.  This was bad in two ways; it was bad because it required a lot of boilerplate code and manual management, but it was also bad because it was a performance hit (since the position was being set by executing an FFL function, rather than being automatically positioned via built-in positioning behavior).

It is worth noting that if some special transformation (like orbiting the parent) needs to be applied to an object's relative positioning, this is still more or less how it's done - via updating `relative_x`/`relative_y` every frame in `on_process`.

One other feature we had was `attached_objects`, which was an early hack we had to connect two objects together - amongst other things it didn't let you alter the position of the connected objects, and furthermore attached objects were removed from regular processing/collision/physics (though they were visible within the game world).  We used it early in development to do a few tricks like having a separate pilot object for our "airplane boss" in Frogatto, or to handle ants coming out of anthills, but it was insufficient for anything more complex.  We needed a better solution, wherein we could customize the offset of the object, and which would handle basic transformations.


### Proper Relative Positioning
We've made a new system to specifically support Relative Positioning, it has the high performance of (for trivial cases) not requiring any per-frame FFL behavior, and natively handles certain conveniences like flipping around the midpoint when `facing` gets reversed.  (NB: it does not natively handle either rotation, or scaling.  It would be nice to add these down the road, but for the time-being those have to be manually-applied via FFL.)

To make an object automatically follow another, you set the object to have that other as its parent - this will not be set automatically when a different object "spawns" another, it has to be done explicitly.  Once you do this, it will automatically stay that relative distance away from the parent without any further intervention.  A common idiom is to, in the spawn command, add:   `spawn('object_name', x, y, facing, set(parent, me))`  Once this is done, you can set/query the values "relative_x" and "relative_y", which otherwise work exactly like the regular x,y values.

```
// For example, from object_tracked_dungeon.cfg, the platform object spawns a sound controller.
spawn('sound_source_individual', 0,0, { //since we're parenting, the x and y are ignored
	parent:me, 
	relative_x:me.img_w/2-img_w/2, //center the sound source on platform
	relative_y:me.img_h/2-img_h/2, 
	sound_file:'ambient/Metal-squeak.ogg',
})
```

For certain usages, you need the ability to modify what point the child object is positioned relative to.  For a simple example in game, if frogatto were given a "hat" as a child object, it would look very odd if the hat did not bob along with him in his standing position.  Both different animations, and even individual frames within animations, would need custom offsets.  To do this, you specify what is called a "pivot point".  Pivot points each have a different name, which allows multiple pivot points to be created and tracked.  For example, if one were creating a large creature out of multiple objects, you might have one pivot point for an arm, and a separate pivot point for the head.

First, inside the child object, you need to declare the name of the parent's pivot point to follow: `[set(parent, level.player), set(pivot, 'foo')]`

Second, inside the parent's animation tags, you need to declare the position of this pivot point:  `pivot_foo=x,y`

To make it change per frame, you can provide a list of values, and it will smoothly interpolate between them:
`pivot_foo=x1,y1,x2,y2...xn,yn`



##Examples and design notes:
  * Upon setting a parent object, the relative_xy will immediately be set to the current offset from the parent, rather than to `[0,0]`.  So for example if an object is at `[323,210]`, and its parent is at `[333,212]`, its new relative_xy will be `[10,2]`.  If you set the relative_x, relative_y values at the same time that you declare a parent object, they will override this setting.  (In a list of commands, set them after the parent, since the act of setting the parent would otherwise overwrite them.)

  * `relative_x` and `relative_y`, by default (if an object has no formal "pivot point" declared), are measured relative to the parent's midpoint.   If it's solid, `midpoint` means center of its solidity.

  * If you set a child object to an absolute position whilst it has a parent, the new setting will be ignored, and will be overwritten on the next frame by the existing relative_xy setting.  Similarly, any velocity or acceleration values will, although internally calculated, be immediately overridden and thus will have no effect.

  * Relative positioning does respect facing - if an object reverses its facing, the relatively-positioned child will have it's position flipped across the parent's midpoint.  The child will also reverse its facing, which makes sense for common usages like placing a hat on a character.

  * From an outside perspective, one might reason that instead of making new `relative_x`, `relative_y` variables, we could have instead had a boolean that, when active, would make `x` and `y` store a relative position rather than an absolute position.  We chose not to do this because many internal calculations need the vanilla versions of `x,y` to work correctly - we also chose not to do this because whilst `x` and `y` are no longer possible to set, they're still very useful to read - other objects may still be interested in the position of a relatively-positioned object.