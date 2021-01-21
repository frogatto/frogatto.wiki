Anura supports motion blur by allowing a custom object to have a number of **blur objects** attached to it. When a custom object is drawn it also draws a copy of itself for each blur object it has attached. A blur object contains a set of properties that should be modified on the object before drawing it.

For example, to do a simple blur we might create and attach a blur object every frame which has mid_x and mid_y set to the object's current location. This will cause an object to draw copies of itself from past frames. We might also choose to save properties such as rotation and animation. We might choose to set alpha to a lower value to give a blur.

Custom object's **blur** property is a [blur_object] which is a list of all attached blur objects. The blur_object() function constructs a blur_object. Blur objects have a duration after which they expire and are removed. Blur objects may animate some of their properties -- such as making the alpha decrease over time.

## Example

A simple motion blur:

    events: {
        draw: "add(blur, [blur_object({
            mid_x: mid_x,
            mid_y: mid_y,
            alpha: 128,
        }, {
            duration: 6,
            animate: {
                alpha: 0,
            },
        })])"
    }

An object using this approach would display copies of itself for the last 6 frames -- with the mid_x/mid_y it had at that time. The alpha will be set to 128 interpolated to 0 over the 6 frames of the blur object's existence.

![Example of Frogatto using this code](http://www.theargentlark.com/screenshots/frogatto/618.png)

Note that the first argument to blur_object() accepts a map of any properties the object holds -- built-in or user-defined. The second argument contains settings for the blur, including the following:

  * duration: the number of frames the blur object will remain for
  * animate (optional): a mapping containing a subset of properties the blur object modifies. Over the duration of the blur object the properties will be interpolated to values provided by animate. Note that while any properties of any type can be modified by a blur object, only interpolatable values (numeric or lists of numerics) can be animated.
  * easing (optional): a function(decimal)->decimal which modifies the easing used by animate. 

## Advanced Example

We might create a smoother blur by storing the position of an object between frames and interpolating the difference in position and creating multiple blur objects, with a low alpha value.

    properties: {
        _previous_pos: { type: "null|[int,int]" },
    },

    events: {
        draw: "[
	if(_previous_pos != null,
		add(blur,
			map(range(nblur), blur_object({
           		mid_x: mix(_previous_pos[0], mid_x, ratio),
	            mid_y: mix(_previous_pos[1], mid_y, ratio),
	            alpha: 16,
		    rotate: rotate,
	        }, {
	            duration: 4,
	            animate: {
	                alpha: 0,
	            },
 	       })
			where ratio = decimal(value)/decimal(nblur)
		   )
		)
		where nblur = 10
	),
	
	set(_previous_pos, [mid_x, mid_y]),
	]"
    },


![Example of Frogatto using this code](http://www.theargentlark.com/screenshots/frogatto/f13.png)

Note the differences in the smoothness of the blur in each example.

## Technical Details and Caveats

Note that blur objects are kept light weight by storing minimal state themselves and simply using the object itself to do the drawing. Before drawing the object is modified according to the properties the blur object sets and then after drawing the object is modified back to its original state. This uses the normal logic for setting object properties, and it's the user's responsibility to ensure that mutating properties doesn't cause undesirable side-effects (for instance if an object property has an onchange set).