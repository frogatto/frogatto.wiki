Every engine has warts, we're no exception.  Some of these are bad things we've just never had the time to fix, others are necessary design constraints.  If you're making stuff in Anura, these are all important facts well worth being aware of:

###### Collisions:
 * Anura's designed so that any overlap of solid areas, _ever_, will cause the game to throw an assert - our physics engine is designed with strong enforcement of this rule as a basic assumption of how it detects collisions.  At any point where the movement of two objects would have caused them to overlap, our engine will instead cancel any further movement (leaving the two objects 'pinned', adjacent to each other), and fire a collision event, which you're expected to do something with.  The engine for handling this is quite robust; in the sense that we trust it to never cause this accidentally through regular physics - collisions won't ever push objects into solid terrain by accident.

  However, direct manipulation of object solid-areas, and direct manipulation of an object's position (i.e. just setting the xy position rather than using velocity) **can** trigger overlaps which will cause an error.  In any case where you do this, the engine will send a suite of appropriate recovery events you can use to get out of this without crashing the game.  If you don't use these to restore the object to some position where it's not overlapping another object, though, the game will assert (deliberately cause itself to crash).

#### TODO:  document what these collide-recovery events are, or link to them

 * To ensure collisions don't throw an error when objects change animations, objects should always maintain the same width/height of their solid area in different animations.  Try to avoid this if at all possible; don't ever change it just to be 'cute' and fine-tune the size from frame to frame; only change it if it's a big, important part of gameplay (like the classic Mario ducking where ducking halves his collision height to allow him to slide under obstacles).

 * Dynamic removal or addition of feet can sometimes cause an object to erroneously think it has illegally overlapped the ground it's standing on.  I suspect that due to the shape of the underlying solidity box (an inverted "house" silhouette, done to allowing walking up slopes), that 1 pixel's worth of height might be getting rounded off by the algorithm to determine the diagonals, making the object a pixel taller or shorter in one state.


###### Physics:
 * Objects can't move in the X direction, via acceleration, unless they have `traction`.  Traction is normalized to a scale of `0`-`1000`, where `1000` represents 100%; what this percentage measures is how much of your acceleration will actually get applied - if your traction is only 500, your acceleration will effectively get halved.  This mechanism does not apply to acceleration on the Y-axis.

  There are also two other settings: `traction_in_air` and `traction_in_water`.  These exist to make it so that landborne (walking, ambulatory) creatures that aren't supposed to have any ability to fly, _don't_.  By having `traction_in_air` set to zero, the moment their feet leave the ground, they lose all X-axis acceleration.  This allows us to have nice physical behavior where they'll briefly become airborne by jumping off small ledges and such, and not rocket forward.  Without this, they'd be in a new condition where their normal forward acceleration of walking was still being added to their velocity, but suddenly, by being airborne, they'd no longer be affected by the built-in `friction` behavior, the lack of which in practice tends to multiply their speed by a factor of 5-10x.

   The reason we don't apply this to the Y-axis is that most such landborne creatures will always have the standard downward y-acceleration of gravity, regardless of whether their feet are on the ground or not.

###### Performance:
 * An object will become inactive when it is half a screen width off the screen.  What this means is that the object is essentially 'paused';  it will not change its position, and will not process any formulas in its events.  This is done for speed reasons.  If you absolutely need an object to never do this, you can set "always_active".   Another very useful setting is dies_on_inactive, which will delete an object instead of pausing it.  This is very useful for shots passing offscreen, or for effect particles.

###### Memory Management:
 * Our memory management is mostly bulletproof except for one caveat: **don't create circular references, or you'll leak memory**.  A circular reference is when object A has a var, storing object B - and object B has one storing object A.

   Our memory management works by reference counting (a tradeoff we made versus actual garbage-collection because reference counting is fast, and doesn't have intermittent pauses; it's predictable and can be relied on not to cause hiccups in the game).  This means each object in memory only exists as long as something else has a "reference" to it - if the number of other things referring to something ever reaches zero, it's deleted.  Metaphorically, they're like strings tied to a helium balloon - as long as _someone_ has a string, you're cool, but as soon as no one does - off it goes.

  When an object is created on a level and is active in gameplay, the level itself has a reference to it, and thus it sticks around nicely until the level ends.  Many objects need to acquire references to other objects to do things with them, and sometimes even these things in turn need to refer to something else.  As long as there's no loop in the chain of dependency, when the level ends, the whole set will collapse like dominoes, being correctly deleted one after another (because at one end of the chain, there will be one object with nothing referring to it, and once it's deleted, then whatever _it_ referred to now has nothing referring to it, etc, until they're all gone.  If there are loops, though, there's no "weak point" for them to start dissolving, and they will persist in memory until the game quits.  Every time something like them (say, perhaps, this occurs on a certain monster type) is created, it'll guzzle up a little bit more memory, until finally the app will run out and crash.

  **We have implemented a new garbage-collection system which is meant to ameliorate some of this** - when a level ends, we'll do a garbage-collection pass to get rid of circular references.  The above suggestions, however, are still very much worth following, unless you have a strong reason to have a circular reference, try to avoid having one.  (I.e. such a situation would be one where it's just the most natural thing to have a child that does stuff to its parent, and a parent that does stuff to its child - and trying to work out some alternate way of sending the signals would be very convoluted.)  Our garbage collection system seems to work reasonably well, but the sample size of games-made-in-our-engine that have been tested against it is quite small, and it also only runs at the end of a level.  If you have a game with any levels that can run for indeterminate lengths of time (say, a civ-style game where someone effectively runs in the same gameplay context for hours), the garbage-collector will never get fired.

###### General Programming
 * Excessive recursion can cause a 'stack overflow'; a situation where the chunk of memory designed to hold the list of functions that we're currently running runs out of room to store new ones.  **In general, you should be concerned if you're writing anything that triggers this - even if it's possible to fix it so it doesn't "blow the stack", what you're doing may cause some performance problems.**  Since you're looping over a function indefinitely, you might stall the current frame of the game until you finish calculating whatever it is you're doing, which will make the game stutter right when that happens.  Anura has no way to "set aside" long-and-complex calculations to happen over multiple frames (a programming concept known as 'threading'); everything you run needs to finish up within the 20ms of time between each graphical frame where the screen gets redrawn.

   There are two ways to avoid this; one is to wrap whatever recursive function you're calling with a simple counter to prevent it from running too many times. Frogatto's used this a few times; it's got a global variable called `max_recursion_depth` which gets used by various functions to prevent recursing too deeply.

   Here's an example of some code that used this.  This code was meant to take an object positioned inside some solid rectangle, and to test the solidity of individual 2-pixel-wide rectangles, going down, until it finds the first open one (i.e. discovers the 'bottom' of the solid area).
   ```
    find_surface: "def(u,v) _find_ceiling_open(u,v,0)",
    _find_ceiling_open: "def(u,v,counter) if(solid(level,u-1,v,2,2,'debug'), if(counter<max_recursion_depth, _find_ceiling_open(u,v+2,counter+1), [u,v]), [u,v])",
   ```

   **The better way to do safe recursion is to use a built-in engine-level feature that enables [tail-call optimization](https://en.wikipedia.org/wiki/Tail_call).**  There are a number of engine-level tricks that programming languages can do which can allow it to not have to allocate more memory to repeatedly call the same function, if it's sure it's *the exact same function*.  If you supply a function in the following form, it'll allow it to use this optimization:

   > This particular example is an implementation of the 'factorial' function from math; i.e. the function where `factorial(2) = 3 * 2 * 1`, or `factorial(5) = 5 * 4 * 3 * 2 * 1`.

   ```
factorial: "def(int n) ->int
base n <= 1: 1
recursive: n*factorial(n-1)"
   ```

   There are a few special restrictions here;  you can only have one recursive call in the `recursive` segment.  The `base` segment may not have any recursive calls in it.  The `base` segment exists because many formulas like this are equal to a simpler (or strange) value when `n` is equal to `0` or `1`; it's possible to have more than one `base` segment, since some common formulas like the 'fibonacci' sequence (1 1 2 3 5, etc) have special rules for both the first and second position.

   This sort of style of breaking a function into what are *basically* if/else clauses for various sets of values are what some other languages call 'guards', or 'pattern matching'.  We don't use this syntax anywhere else in Anura, but it's a name worth knowing, since some other programming languages use it extensively (like Haskell, or Elm).

