###### Misc
* `time() -> timestamp` — returns the current real time


###### Code Evaluation
* `bind_closure(fn, obj)` — binds the given lambda fn to the given object closure
* `cancel(fn, obj)` — When encountered, do not execute any code after the next `;`.
* `eval(str)` — Evaluate the given string as FFL. Unlike every other function in Frogatto, this one will try its hardest to not cause errors. It doesn't 'fail fast'. This makes it safe for parsing user input. (Unlike Javascript's eval(), this one is 100% safe to use.)
* `delay_until_end_of_loading(string)` — delays evaluation of the enclosed until loading is finished
* `execute(object context, command cmd)` — this function will execute the command or list of commands given by cmd on the object given by context. For instance, animation('foo') will set the current object to animation 'foo'. execute(obj, animation('foo')) can be used to set the object given by obj to the animation 'foo'.
* `fire_event((optional) object target, string id, (optional)callable arg)` — Fires the event with the given `id`. To handle an event fired as `'my_event'`, in the old event handler syntax this would be `on_my_event: "[commands]"`. The new form works similarly for custom events, as unlike built-in events they need a plus before them: `events: { "+my_event": "[commands]" }`. A fired event is dispatched to the current object by default, or the `target` object if given. Sends `arg` as the event argument if given.
* `schedule(int cycles_in_future, list of commands)` — schedules the given list of commands to be run on the current object the given number of cycles in the future. Note that the object must be valid (not destroyed) and still present in the level for the commands to be run.
* `set_var(string varname, variant value)` — sets the variable named varname within the current object. Note that you should generally use set(vars.blah, x) rather than set_var('blah', x). The only exception is if you want to create the command and save it for later execution on an object you don't yet have access to -- most useful with the spawn() function.
* `sleep(decimal seconds)` — When encountered, wait for the specified time before running the FFL after the next `;`.
* `sleep_until(condition)` — When encountered, wait for the condition to be true before running the FFL after the next `;`. For example:
```
frogatto.say('hello!');
frogatto.walk(1); //start walking to the right
sleep_until(frogatto.x > 500); //wait for frogatto to be past x = 500
frogatto.say('I say, hello!')
```
* `sleep_until_animation_finished()` — When encountered, wait for the current animation to finish playing before running the FFL after the next `;`.
* `swallow_event()` — when used in an instance-specific event handler, this causes the event to be swallowed and not passed to the object's main event handler.
* `swallow_mouse_event()` — when used in an instance-specific event handler, this causes the mouse event to be swallowed and not passed to the next object in the z-order stack.
* `query(object, str)` — Equivalent to object.str. You may also use execute(object, str).
* `proto_event(prototype, event_name, (optional) arg)` — for the given prototype, fire the named event. e.g. proto_event('playable', 'process')

###### Visual Effects
* `circle_light(object, radius)` — creates a circle of light with the given radius
* `blur(int alpha=0, int fade=10, int granularity=1)` — creates a motion blur for the current object.
* `add_particles(string id)` — adds the particle system with the given id to the object
* `animate(custom_obj obj, map attr, map options)` — Smoothly animate an object's attributes from their current value to those in the attr map. Default duration is 10 frames, or 1/5 of a second. Options is typed as ` {on_process: null|commands, on_complete: null|commands, name: null|string, easing: null|string|function(decimal)->decimal, duration: null|int, replace_existing: bool|null, sleep: bool|null} `. If sleep is set to true, Anura will not execute code after the next `;` until the specified animation has finished. Additional easings (as visualised on [[easings.net|http://easings.net]]) can be found in lib.math. replace_existing works on animations with the same name; so if you have `foo` and `bar` both running and queue up another animation named `bar` with `replace_existing: false`, the newly-queued animation will run after bar has completed. Example: `animate(level.player, { mid_x: 100, mid_y: 100, alpha: 128 }, { duration: 100 })`
* `animation(string id)` — changes the current object's animation to the given animation. time_in_animation is reset to 0.

###### Position
* `set_mid(object, target)` — Sets the `object`'s midpoint to that of target. Target may be a list or another object. Set(mid_xy, obj.mid_xy) does the same thing, though, so this can be considered deprecated.
* `get_mid(object)` — Returns the midpoint of `object` as a list.
* `facing(int new_facing)` — changes the current object's facing according to the value of new_facing (1 for right, otherwise left).



###### Object Management
* `die()` — causes the current object to die. The object will receive the on_die signal and may even use it to resurrect itself. Use remove_object() to remove an object from play without it receiving on_die.

###### Widget Management
* `get_widget(object obj, string id)` — returns the widget with the matching id for given object
* `clear_widgets(obj)` — Clears all widgets from the object.
* `set_widgets((optional) obj, widget, ...)` — Adds a group of widgets to the current object, or the specified object
