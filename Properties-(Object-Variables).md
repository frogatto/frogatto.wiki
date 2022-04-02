In Frogatto, properties hold the place of that variables and functions do in other languages. In addition to this, a property can also hold some metadata about what it does and how long it should last.

## Variables 
To make a variable, in the `properties: {}` tag in an object, we say:
```
properties: {
	basic_boolean: {
		default: true,
	},
}
```
We can now use this variable in our event handlers:
```
on_create: "set(basic_boolean, not basic_boolean)"
```
This example flips the initial value. This is what we call a "data-backed property", since it stores data between the times we access it. If we wanted to make basic_boolean unflippable, we could write it out as follows to keep people from changing it: 
```
basic_boolean: true,
```
It is more succinct to make a constant value than a variable one because most of the "variables" we use in Frogatto are actually constant in nature. Another way to define a constant would be:
```
random_choice: "2d6",
```
This would, each time we queried it, constantly return a random value between 2 and 12. The value would change each time, but we could never accidentally overwrite our random_choice with a static integer.

## Functions

To define a functional property, you can say:
```
properties: {
	double: "def(decimal x) -> decimal x*2",
}
```
If we define this in an object and select the object in the debug console, typing `double(5)` will return `10` and an error in the logs the console tries to figure out how it should execute `10`.

We can also do something like:
```
properties: {
	_padding: "[15,15]", //Vertical and horizontal padding.
	screen_size_with_padding: "zip(level.camera_position[2:4], _padding, a-b*2)",
}
```
`screen_size_with_padding` is a "function" that takes no args, so we can leave the def() stuff off. Return type is once again implied, just like in the first example on the page. Since it looks like a variable now, we can call it like a variable. For me, putting `screen_size_with_padding` in the console gives `[770, 570]`. (`level.camera_position` gave `[0,0,800,600]`.) If we want to type this, we can use a static cast like ```screen_size_with_padding: "[decimal] :: zip(level.camera_position[2:4], _padding, a-b*2)",```.

All variables you will interact with in Frogatto are properties, but [[many are built in to the engine|Object-Properties]]. For example, setting x to 5 will not set x to 5, it will move the sprite position to be five pixels right of the level origin. When you query x again, it will derive x from the sprite position on the level, giving 5.

## Reference of Keys/Values 

A property is private to the object if it is prefaced with an underscore, such as `_padding` is in the previous example.

A property map can have the following keys. A sensible default for all these are implied by the previous single-string formats, and it is rare that we have to break out these long-form definitions.
* `type`: A pipe-delimited list of types. eg, `"string|null"`.
* `default`: The initial value for the variable. Interpreted as ffl, so strings must be quoted like `"'standard'"`.
* `editor_info`: A map containing the editor entry definition for the property. eg, `editor_info: {type: "boolean", value: "false",}`. An object exposing a property like this will need an editor_info entry, which looks like `editor_info: {category: 'for the drop-down menu', help: 'text to display on mouseover'}`. (This is generally placed before the `properties: {}` definition, after single-line variables are initialized. See the [[style guide|Style-Guide-for-2014]] for more on organization.)
  * `type`: Probably one of `"enum"` (various types), `"boolean"` (bool type), `"int"` (int, compatible with decimal), `"points"` (```[[int, int]]``` or ```[Point2d]``` from the lib_2d module, I think.), `"decimal"` (decimal), or `"label"` (string label of another object).
  * `value`: Initial value for the variable, eg, `"'standard'"` or `"mid_x-(7*32)"`. (Conflicts with default of property, probably shouldn't use both at once.) Generally specified for everything but label.
  * `enum_values`: If `type` is set to `enum`, this is what's in the list. eg: `["none", "standard", "iPhone", "iPad"]`
  * `min_value`: For an `int` or `decimal`, the minimum value of the slider. Defaults to -100, iirc. 
  * `max_value`: Defaults to +100.
* `get`: A plain property, specifies the value of the property. For example, `get: "x+5"` would make the property always return our x position with an offset.
* `set`: A single-arg function, runs when the property is set to a value. For example, `set: def(int x_in) -> commands set(me.x, x_in-5)` would set our current x position to the value passed in less the offset. (Note: I believe there is some way to access property-specific storage, so you could theoretically make tiny little state machines.)
* `set_type`: If `set` is set to a plain string, such as `set(me.x, value-5)`, `set_type` would be set to `int`. This would be equivalent to the example for `set`. `get_type` is just the `type` field.
* `init`: The results of this FFL string is assigned to the _data variable in a data-backed property when the object is created. 
* `variable`: `true` (default) or `false`. If false, disables `persistent`, `dynamic_initialization`, and changing.
* `persistent`: The value of the property is saved when you save the game.
* `dynamic_initialization`: I'm not sure about this one. I think it defers the type-check of the variable until after the object is actually made and any setters have been run, eg in [[spawn|https://github.com/frogatto/frogatto/wiki/Object-Functions]]().

For a simple example of an enemy, check the [owl.cfg](https://github.com/frogatto/frogatto/tree/master/data/objects/enemies/animals/owl.cfg) object.

## History
Disclaimer: This either doesn't work any more, or should be treated like it won't work very soon. It is presented only as a historical curiosity, a quirk of language design.

Properties can be switched around from constant to variable to get/set to function without any change required in other areas of code. This means you don't have to specify something, for example, as `unsure_of_the_future: "def() 5"` because you might need to scale 5 to some other variable later. The system before this, especially until v1.2, was to: set functions in a `functions: ""` block (accessed via me.name), variables that we wanted saved in `vars: {}` block (accessed by `me.name` or `me.vars.name`), constants (eg, `variable: false`) in `consts: {}` (accessed by `consts.name`), and temporary variables which we didn't want saved (eg, `persistent: false`) in `tmp: {}` (accessed via `tmp.name`). This made it difficult to switch between, say, a constant 5 and a functionally-derived 5. In this incarnation, functions were purely functional - they didn't get the current object passed to them for free like properties do. This mean we would often see functions taking `level` or `me`/`self` as their first arg. This proved to be annoying, and was removed for properties. While properties can be more verbose, they are much more flexible. We would not have discovered what we needed if we hadn't been able to go through the original system first.