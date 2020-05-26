All expressions in Anura are stored as a particular data type.  This is used by our "strict mode", which amongst other things, protects you from accidentally feeding in function parameters that are quite different from what the code you wrote to receive them can handle.

Generally, the engine refuses to let you assign a type to some variable that can't store it (or pass a type into a function that doesn't understand it).  To get around this, you generally have to winnow down the type through type-inference, or use type-casting.  95% of the time, automatic type inference works really well; we have a means to manually infer/insist that something is a type if the automatic type inference system gets confused.  We also can actually convert the underlying data to a different type.

# General Concepts
##### Type Casting
Type inference is just the bookkeeping wherein the engine tries to keep track of what's legal to pass into what; it's like a label on a box.  For example, if you mislabeled a burger as a steak, "type inference" would be replacing the label so it correctly says "burger".

Type *casting* is when you have a steak labeled as a burger, and you fix the problem by actually grinding the steak into a burger.  Or to drop the metaphor; when you turn a `decimal` into an `integer` by rounding it.  It's a really apt metaphor;  like a steak->burger grinding, rounding a decimal to an integer is a destructive, one-way conversion.  You can't get those decimal places back; they're deleted if you convert them.

Generally in frogatto, manual type-casting is done via a function that's got the same name as the type; for example you can make a string out of a number with `str(3)`; or a boolean out of a number with `bool(0)`.

We do have automatic type-casting; if there's a conversion that doesn't destroy data, then the engine doesn't need to ask you what you'd want to do with it if there's only one reasonable option.  An example of this would be if you provide an integer to a function that expects a decimal.  The purpose of forcing you to manually type-cast things is that it's extremely common for you to need to make an intelligent decision about what to do - the number of times you need to `floor()` or `ceil()` a decimal might be a minority compared to just `round()`ing the thing, but it's a big minority; it's at least 1 in 10, rather than 1 in 10,000.  By comparison, if we asked you to manually convert an int to a decimal..  well, what you'd always do is just provide the exact same thing with a `.0` at the end.  There's not an 'intelligent decision' to be made there, and information isn't being deleted, so the engine just safely does it for you.

##### Type Inference
Type inference is really like a "natural form of type-casting";  it happens when you do something that, in the eyes of any human, rules out the possibility of something being a different type.  For example:  `if(foo is int, do_stuff, other_stuff)`.  In that `do_stuff` block, we're 100% sure that `foo` is an int.  These are a lot like unit tests you might write in something like javascript/ruby/python, except the engine is basically watching your back and it'll catch you if you forget to check for a certain type.

The thing that's cool about this is that even though we have an `any` type (where we don't know what type it is) or a `null` type (where it's 'nothing'), they're not some sort of cheap copout where you're just secretly turning the type-system off, and breaking the rules - instead, they're the way to make the engine hand-hold you through unit-testing all the possible edge-cases, and preventing any possible bugs from bogus data.

##### Type Unions
Now, that would be really annoying if you truly had to check "all possible data types" every time you weren't sure (and had an else clause in your `if()` conditional that actually did something with the variable); that'd be a nasty nest of something like 5-8 different `if()`s inside each other.  Ick.  Not only that, most of the time when we're not sure what type something's going to be, we definitely can narrow it down to just one or two types;  for example, sometimes we do a point-target as just a raw `[x,y]` pair, but we've often found it convenient to make functions that accept it also accept a `custom_obj`, since those always have `x` and `y` values for their position.  So what we've done, is we've built a feature called **type unions** where if you know something is just one of two types (such as `int` or `string`), you can declare it as such (`int|string`), and then you only have to have one `if()` check, and then you're set; you've handled both possibilities of what the thing could be.

##### Interfaces
We also have a feature, **interfaces**, that handles common cases like the target thing above;  when you know you want something that has an `x` and `y` member, but you don't care if it's just the raw pair of numbers (provided in this case as a map `{x: 2, y:4}`, or as part of an object.  An interface just makes sure it lives up to providing those ingredients, and spares you from even needing the `if()` clause.  There is one gotcha with interfaces; if you have child members that have the same name, but different meanings in multiple objects (for example, `attack` meaning attack-damage in one object, and `attack` meaning number-of-attacks in another, then you'll hobble this safety check.  This is very rare, though, if you use verbose names.  If you frequently used single-character property names like `u`, `t`, and `v`, though, you could quickly trip yourself up.

##### Manual Type Inference
Manual Type Inference (or type-insistence if you'd like) can be done via:  `string <- my_val`.  You'd only use this if (for whatever reason) the automatic type-inference system just can't figure something out.  This is sad to use because it defeats type checking, and makes it possible to have an error at runtime, rather than load time.  You might use it like so, if for some reason the engine can't see the obvious `if()` clause eliminating a possibility:
```
if(my_val is string, do_stuff(string <- myval) )
```
So it's a shame it's not _perfect_, but it works the vast majority of the time, and is overwhelmingly worth having.  Having "used it in anger", the automatic type inference system is really quite good, but occasionally crazy linkages between the levels and the objects on them leave it confused as to what type something is supposed to be - even though, to a human, the obvious fact is staring the engine in the face.  Typically if you run into this, a sign that this is afoot is that an object should be a specific type, but the engine is interpreting it as "of type `any`".  It also might crop up with type unions, or special rules like the module.cfg file declaring the player objects to always be a special type.

##### Basic Data Types
We have some values where an obvious value-in-memory gets stored:
* int
* decimal
* string
* functions
* object (references, really)

We have a few special data types:
* null
* any
* commands

And we have a few container types:
* list
* map

Our containers can store any kind of data in them, and the data can be mixed if you're like (mixing strings and ints in the same list), however, be aware that this will put the onus of lots of manual type-checking on you, whenever you use such a thing.  Maps with pre-named elements where an element of a certain name points to a specific type don't suffer from this.

I could start with the basic data types (strings, ints and all that); they're described below, but for understanding the engine, I think it's much more important that we cover a different basic data type, first:

# Basic Data Types
### Commands
Firstly, all expressions resolve to a value.  _Period._  It's a bit confusing, because there are often snippets of code in an Anura game that look like this:
```
on_process: "animation('normal')",
```
That statement says that during the process event (i.e. once every frame of the game), we want to execute the following line of code.  That line of code looks like an instruction to "do something", it doesn't look like a numerical/textual value - how can it resolve to a value?

The trick lies in how our engine handles the core design problem of a "game loop".  During each frame, it runs through a bunch of expressions inside all the different object files (the player, the monsters, etc) that describe what it's supposed to do - these include things like changing an animation, removing/adding an object, subtracting hitpoints, etc.  The big trick is; we don't run through these commands _whilst we're deciding what to do_ because they could change what we decide to do as we're in the process of doing it - at worst, we could be expecting to read a number from another object, but end up having a disaster where that object gets removed by something else, first.  That's a whole sea of problems called (http://en.wikipedia.org/wiki/Race_condition)[race conditions], and by designing our engine to avoid them, you don't have to worry about these.

Instead, we pile up all of the changes we want to do at the end of the frame, which ends up eliminating how they 'depend on' other stuff, and then we run them all in sequence.  **An expression that describes one of these "change something" instructions is of the `commands` type.**  Part of why we're able to do this is that - if you look at any complicated expression; once you resolve any part of it (merging, say, `3 + 5` into `8`), everything else 'boils away' and you just get left with a straight list of `commands` to run.  For example:
```
on_process:  "if(cycle = 100, animation('explode'), animation('normal'))",
```
In that expression, you'll never have both sides of that `if()` execute.  Ultimately, once you crunch the expressions (let's say it's cycle 80), all you're left with is merely:
```
animation('normal')
```
And that's just a `command`.  Quite often you'll have a series of them, but at the end, they'll be all that's left.  So commands are a fundamental part of our engine, and they're very frequently the return type of a function.

##### Caveats of how 'At the End of the Frame' processing works:
For an example of what the "run it at the end of the frame" timing's consequences are, consider the following:  If `x` is currently `5`, `[set(x, x+10), debug(x)]` will print `5`.  On the next frame of the game, it will print `15`.

This may seem confusing if, in your head, you're imagining the game as running a command like:  `set x to itself + 10, then print the value of x`.  That's not how it works.  Instead, it's prepping a series of completely independent commands, with all the internal "numerical ingredients" completely evaluated - this means that something like `x` that depends on an external value is gone, and is now just directly "that value".  Instead, what the game is actually running is the following two commands: `[Set x to 15. Print 5.]`

This might seem simple enough, but if you're used to thinking in imperative-style programming, this can really drive you crazy when you get into some more complicated stuff.  You can't mess with the ingredients of this frame's calculations and "tweak" them before they actually get processed to make some clever iteration trick work.  It's always fairly easy to do the same thing in a functional style, but if you slip back into imperative-style thinking right when things get complicated, you'll end up with some fairly goofy bugs which you'll probably be blind to.  You'll miss them because the act of slipping back into habits means you're doing something complex enough that your brain's really tapped out and doesn't have spare bandwidth to introspect on itself.  It's the worst time for it to do something like that, but if you're aware at least, you can fight it.

So let's look at this common source of baldness:  In this example, we're building a list of point targets; we've got one already - let's assume that `list` is set to `[[10,5]]` before this event is fired.  Now we want to add three more to it from a list of objects called `chars`, pulling in their `x,y` coordinates.  They're at: `1,2`, `3,20`, and `0,6`, respectively.
```
on_find_targets="
  map(chars, 'char', 
    set(list, list + [[char.x, char.y]]))
  where chars = filter(level.chars, 'char', char.type = 'target')"
``` 
If we were to `debug(list)` in another event, we would find that `list` contained 
```
[[10,5],[0,6]]
``` 
What's going on? Aw man...  maybe we did something wrong with `filter()` or `map()`; those are scary and complicated.  We **clearly** set the list to be added to correctly.

Well, not quite.

As we know, a [FormulaMap](`map(...)`) command returns a list. Since `set()` returns a command, and all the ingredients that go into that get 'evaluated' before the end of the frame when we run all the commands at once, what we'd actually ended up running, was a list of commands that looked like: `[Set list to [[10,5],[1,2]]. Set list to [[10,5],[3,20]]. Set list to [[10,5],[0,6]].` Each time we iterated over our `set(list, ...)` function, we got a fully independent command. Since all the commands were determined before any were ran, we set `list` three times and we could only see what we set it to the final time, because a `set()` command overwrites the value that comes before it (if you set something to `3`, `4`, then `5`, and then ask what value it is when it's all over with, it's going to be `5`). The correct way to set our list would be:
```
on_find_targets:"
  set(list, 
    map(chars, 'char', [char.x, char.y])
  ) where chars = filter(level.chars, 'char', char is obj target)"
```

### Decimals
Decimals store numbers.  They're almost always what you should use.  Our decimals can store any value between `-2^63/10^6 to 2^63/10^6 ... which comes out to (9.2 * 10^12)`.  In english:  up to a trillion.  Fairly roomy, but might break down if you're doing and sort of math that changes orders-of-magnitude, like square-root calculations and such (check out the `hypot()` function if you're doing that, btw, you won't regret it).

If you keep adding and subtracting to one of these for a long time, it will "wrap around" like a clock, and you'll start from the other end. 90,000,000,000 + some more will turn into -90,000,000,000 after adding to it for long enough.

### Int
Integers store whole numbers only, not fractions.  Our integers are "32-bit signed", which means they can be positive or negative, and they can store values from:  ` -2^31 to 2^31 ... which comes out to 2.14 × 10^9` (in english, up to a billion).

The point of using integers isn't any fluff about optimization or memory-usage or any of that crap.  **Use integers when the value you are storing is intrinsically indivisible.**  Like, when you're talking about, say, the number of shots the player has on the screen - there's no such thing as "half of a shot".  If one does come up in your calculations, then it's probably a mistake, and you'll want to know about it and fix it.

If you try to add an int and a decimal (or other arithmetic operations); the result will be a decimal (because that doesn't destroy information).  If you try and set an int to a decimal, implicit rounding would destroy information, so we force you to make a human decision how that's going to be done.  There's an `int()` function which is really just the classic `floor()` function by another name - it always rounds down, so `lib.math.floor(1.9)` would equal `1`.  `lib.math.ceil()` always rounds up.  `lib.math.round()` rounds to the nearest whole number just like you learned in elementary school.

### Booleans
A boolean statement evaluates to either `true` or `false`. Operators that produce a boolean value include =, !=, <, and so on.  An `if()` function takes a boolean value for its first argument, and a `filter()` function takes one as the last augment.  You can cast to a bool with the function `bool(expression)`; passed into this, `0` will be considered `false`, and any non-zero number, `true`.  It's also worth noting that `null` will be considered `false`, but any objects or strings will be considered `true`.

Boolean functions may be combined with `and`, and can also be prefaced with `not` for negation. You can't say `and not`, however, so enclose the boolean to be negated in brackets.

### Strings
Anura has strings, which can be delimited with single-quotes.  `'I am a string'`  They can also be delimited, perl-style with the letter `q`, and whatever character-pair comes *immediately* after that `q`.  For example, parentheses are popular:  `q(I am a string.)`  In part, because this style lets you use single-quotes inside the string:  `q(I'm a string.)`.

Using tildes `~` marks a string as being "translatable", which means if you run gettext on your Anura Module, it'll pull out a giant list of every translatable string, and set them all up to be translated by another person, into a different language.  It also solves the 'escaping quote-marks' problem, so you can use single and double quotes in dialogue just fine.  Dialogue between characters is obviously the big application of this.  

It's worth noting that `\n` acts as a newline, and `\\n` acts as a newline that won't get eaten by the editor when you save a level.  For dialogue that's written inline in a level file, always use `\\n`.

Strings can be concatenated with `+`, for example: `'I'll charge you ' + 4 + ' dollars.'` Strings can also evaluate expressions inline: `'I'll charge you {4} dollars.'`  Only during these ops is 'number -> string' implicit typecasting considered intentional; if you try to `set(my_string, 1)`, it'll complain.  In this case, the `str()` function will do the explicit cast.  For example, a working chunk of code there would be `set(my_string, str(1) )`.

Remember that these concatenations and `{4}` substitutions can accept any expression that can convert to a string, so if you want to actually, say, calculate a price that a shopkeeper is going to tell you, based on some math, or by referring to some value in another object, you totally can.

### Lists
Lists are your basic way of storing "more than one of something".  They're synonymous with what most languages call "arrays".  You can have a list of numbers, a list of strings - a list of other objects;  you can also mix-and-match as needed and have a list that's got both strings and numbers in it (though with type checking you'll need to explicitly say that you're doing so).

A list in FFL is created using the syntax `[thing1, thing2, thing3, ...]` and so on. Let's set the property `var` to `[a, b, c, d]`. If we want to access `a`, we would check `var[0]`. Similarly, if we wanted to check `b`, we would look in `var[1]`. A slice of the list may be obtained using the syntax `list[e1:e2]`. For example, the statement `debug(var[1:3])` would print `[b, c]`. `debug(var[2:4])` would print `[c, d]`. If you want to add to a list, you must append another list. For example, `var + [e, f]` would be `[a,b,c,d,e,f]`. It is important to remember that you can only assign a variable once per FML event. (See FrogattoMarkupLanguage for more details.)

To iterate over a list, you can use `map(list, 'thing', [*code goes here*])`. The code in the bit where code goes is executed once for every item in the list, and the item is accessed via the variable `thing`. eg, `set(thing.x, thing.x+1)` would set each of the list's elemets's x value to be one higher. It is useful to note that you can iterate through a list by index by saying `map(range(size(var)), 'index', var[index])`.

To make a list shorter, you can use `filter(list, 'thing', *condition*)`. This works much the same as `map(...)`, but instead of returning a list of commands it returns the list you passed in less the elements where the condition did not evaluate to `true`. For example, `filter(var, 'letter', 1d2 = 1)` would randomly select half the list.

### Maps
A map is a set of correspondences between 'names' and 'things'.  You ask for something by name, and you get a value in return.  They can be defined in code as follows: `{'thing_one' -> 1, 'thing_two' -> ~two~, ...} ` and so on. Now, if we set the property `var` to that map, `var.thing_one` evaluates to `1`, and `var.thing_two` would evaluate to the translatable string `'two'`. You can also look up individual slots via an array-style access:  `var['think_one']`.


### Objects
Speaking from my own experience, objects are a bit hard to conceptualize without the touchstone of "custom objects" in the game; objects are like custom objects minus all the game-specific stuff like position, hitpoints and so forth.  They're basically a pointer to a "thing" that has a set of functions built-into it, and carries a collection of variables.  Like custom_objects, a particular type of object would typically be written as a single file on disk, and you'd have a properties block in it, and so on.

#####TODO talk about how objects are usually only from libraries and stuff

Objects get passed around by pointers, but there's no funny pointer arithmetic or anything.  You just get a reference to an object from something, and `set(my_var, the_object_reference)`.  Getting the reference to one is interesting, but handling a reference you've got is dead-simple.  You don't have to worry about memory management, or anything; our objects are automatically reference-counted, and when a level ends, they're even garbage-collected, so circular references aren't a big worry.  When an object doesn't have anything else storing it in a property, the game will just delete it - one such thing that counts is the level; if an object is a `custom_obj` that's a part of gameplay, it'll automatically get attached to the level when you create it, and when it dies, it'll get detached from the level.  The detachment typically kills it, unless something else has a reference to it (this is useful, for example, for a monster-spawner keeping track of how many things the player has killed).  A circular reference would be if you had two objects that referred to each other; a parent (like some fancy floating monster that has a little thing that orbits it - it would be reasonable to write such a thing with both sides needing a reference to the other one).  Try to avoid circular references if you can, but be aware that they're not a big deal if you're not spawning and destroying a ton of them indefinitely.  Take note that when you do set one object to another, you're *not* creating a new object, you're just making a new pointer pointing to the same original object.

##### TODO: does deep-copying have to be done manually or do we have a feature?  It's sure not a common need.

To get a reference, there are a few common techniques.  Most often, what you're getting a reference to is just an object you're creating yourself, from the current object.  You can do that with something like `set(my_var, object('type_name') )`.  The level acts as an object, itself, and it has a container in it containing all of the active `custom_obj`s attached to the level in play, called `level.chars` (the name mismatch is a historical wart we should probably fix at some point; basically we used to call objects characters).  The `level` object has a few other niceties like `level.camera` which returns a list saying where the screen is, or `level.active_chars` for only those objects which are on/near the screen.

### Custom Objects
Custom objects (named `custom_obj` as a type) are all of the moving (or non-moving) objects inside of Anura that make up the game world.  They're a special case of the `object` type that comes along with nice built-in ideas like position, hitpoints, so on and so forth.  Within Frogatto and most Anura games, most objects are inert, non-interactive scenery, and some objects are interactive, moveable things which do things.  Even the player object, is one of these and simply has additional events to respond to the player hitting keys by invoking appropriate behavior (like starting a walk animation when the player presses the right arrow key).

Custom objects all have common variables, listed in ObjectProperties. For more on working with objects, see the GameObjectProgrammingGuide. Objects such as these may be created with ObjectFunctions  such as `object(...)` or `spawn(...)`. 


= Properties =
A property is like a [Functions function], but it can access all the variables an event can. Instead of being declared with a functions="...", a property is described like this:
{{{
[properties]
  fun = "def(var_in), *your code here using var_in*"
  prop = "*your code here*"
[/properties]
}}}
In the first case, `fun`, we have some code which returns some [FormulaDataTypes value] and takes a value. You would call it by saying `fun(x)`. The second case, `prop`, just returns a value when it's name comes up. It is used, simply, `prop`.

Properties can be accessed by using the dot operator on an object. If we have the variable `obj` set to be some object with a property `prop`, we can simply access that object's property by saying `obj.prop`. It is important to remember that properties are executed in the context of the object calling them, so if we want to set a variable in the object where we defined the property and we are calling the property from another object, we need to use the syntax `set(me.variable, ...)` instead of just `set(variable, ...)`.

Properties can also recurse. A property with an ALL_CAPS name is treated as a static constant by the engine. Properties can be typed, the details of which can be found at [[http://www.frogatto.com/forum/index.php?topic=533.0|http://www.frogatto.com/forum/index.php?topic=533.0]].


### Functions
Functions are a first-class data type in Anura; you can write them, and you can store them in the same places you'd store a variable (such as properties), and use them later.  **Note that carefully:  not only can you define them ahead of time, as static expressions, but you can instead make them a variable and replace them on the fly as the game is running.**

What this means is that - instead of essentially saying that your object will always respond to a certain X stimuli with the same response (maybe with an if statement or whatnot in there to give it a bit of dynamism), you can instead just have "what we do in response to X happening" be a variable, and what you do then can be completely up for grabs.  Your object can then be infinitely flexible on that point.

If you need to write a function inline, you can create it with an expression like: `def(var) var/5`.  This won't do anything on its own.  It'll just sit there like an unused tool; like a string or a number; you need to put it to use to make it mean something.  You could for example put it in a where clause:
```
on_process:  "set(velocity_x, dampened_speed(velocity_x)) where dampened_speed = def(var) var/5",
```
Or you could put it in a property:
```
properties: {
	dampened_speed: "def(var) var/5",
}
on_process:  "set(velocity_x, dampened_speed(velocity_x))",
```
Remember that functions aren't _special_; they're just a normal expression type, so you can slot them into more complex conditionals and stuff.  This can be really powerful!  Take this, for example:
```
properties: {
	dampened_speed: "if(stuffy_in_here, def(var) var/5, def(var) var)",
}
on_process:  "set(velocity_x, dampened_speed(velocity_x))",
```
As I said, though, storing them is the real coup-de-grace of dynamic_behavior, opening all sorts of possibilities
```
properties: {
	dampened_speed: {type: "function", default: "def(var) var/5" }
}
on_get_aerodynamic: "set(dampened_speed, def(var) var)"
on_process:  "set(velocity_x, dampened_speed(velocity_x))",
```
With great power comes great responsibility; though setting functions from another object may be a powerful way to reduce code duplication, it does make it less intuitive to track where an object's behavior is coming from.

Functions in Anura can recurse by calling themselves by name.  Since they're all anonymous functions, and they don't have names, you have to put them inside _something else that has a name_ to do this; be it a where clause, or a property.  (This is more generally true of just calling them _at all_, just regular, everyday usage of functions;  it's so pervasive that when you make a property like `double_a_number: "def(x) x*2"`, you tend to think that you're making a function called `double_a_number`, and then writing how the function works.  You're not.  You're actually making an anonymous function, and then putting it in a property that has a name.  This is important because - as alluded to in that earlier example similar to `if(condition, def(x) x*2, def(x) x*4)` - you can put _something else_ in between the act of making the name, and making the anonymous function; some act of control flow, or anything you want.  It's powerful.

**Recursing on a named property, though, is dangerous, because you will overflow the stack (aka crash Anura, hard) with a very small number of recursions; a mere ⪝100 by default.** (The old default, not using the FFL VM, is ⪝5000.)  We have a special solution for this; a special recursion syntax that does some special engine magic to avoid this problem.  If you're going to recurse and there's any chance you don't have a really predictable (preferably guaranteed) and also low-number limit on how many times you'll recurse, use this syntax.  This example searches for an element in a list.
```
    def my_index(ls, item, n)
      base ls = []: -1       #case where we've got to the end of the list and nothing found#
      base ls[0] = item: n   #case where we've found a match#
      recursive: my_index(ls[1:], item, n+1)  #recursive case: no match -- search next item#

```
# TODO:
* Write about type unions; i.e. int|decimal
* Write about the any type, and how it's really just the ultimate type union.
* Write about the null type, and how it only gets used if there's really a case where something might not exist (like targets)
* Write about how commands (and something else?) can potentially be null.
* Write about how strings do empty strings via ''.
* Write about declaring types via ::
* Write about declaring function type signatures, since they've got special rules  (mostly the stuff about parameters, default parameters and so forth)
* Write about casting types with type <- expression.

## Some Built-in Data Types
These data types were found in the source code. They are mostly maps.
```
david@ubuntu:~/anura$ grep DECLARE_CALLABLE src/*.hpp
src/bar_widget.hpp:     DECLARE_CALLABLE(bar_widget);
src/button.hpp: DECLARE_CALLABLE(button);
src/camera.hpp: DECLARE_CALLABLE(camera_callable);
src/color_picker.hpp:           DECLARE_CALLABLE(color_picker);
src/custom_object_widget.hpp:           DECLARE_CALLABLE(custom_object_widget);
src/data_blob.hpp:      DECLARE_CALLABLE(data_blob);
src/dialog.hpp:DECLARE_CALLABLE(dialog);
src/draw_primitive.hpp: DECLARE_CALLABLE(draw_primitive);
src/formula_callable_definition.hpp:#define DECLARE_CALLABLE(classname) \
src/grid_widget.hpp:    DECLARE_CALLABLE(grid);
src/isochunk.hpp:               DECLARE_CALLABLE(chunk);
src/isoworld.hpp:               DECLARE_CALLABLE(logical_world);
src/isoworld.hpp:               DECLARE_CALLABLE(world);
src/label.hpp:  DECLARE_CALLABLE(label);
src/layout_widget.hpp:          DECLARE_CALLABLE(layout_widget);
src/level.hpp:  DECLARE_CALLABLE(level);
src/lighting.hpp:               DECLARE_CALLABLE(sunlight);
src/lighting.hpp:               DECLARE_CALLABLE(lighting);
src/pathfinding.hpp:    DECLARE_CALLABLE(directed_graph);
src/pathfinding.hpp:    DECLARE_CALLABLE(weighted_directed_graph);
src/shaders.hpp:        DECLARE_CALLABLE(program)
src/shaders.hpp:        DECLARE_CALLABLE(shader_program)
src/skybox.hpp:         DECLARE_CALLABLE(skybox);
src/text_editor_widget.hpp:     DECLARE_CALLABLE(text_editor_widget);
src/view3d_widget.hpp:          DECLARE_CALLABLE(view3d_widget);
src/voxel_model.hpp:    DECLARE_CALLABLE(voxel_model);
src/voxel_object.hpp:   DECLARE_CALLABLE(voxel_object);
src/widget.hpp:DECLARE_CALLABLE(widget);
```