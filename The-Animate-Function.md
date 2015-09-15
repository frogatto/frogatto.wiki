example code:

[animate(c, { alpha: 0 }, { duration: 20, easing: lib.math.ease_in_out_cubic })  | c <- level.chars, c.use_absolute_screen_coordinates]
34:34]  <Jetrel_>	Sirp:  to be sure - the first map parameter {alpha: 0}  indicates a value that the engine will tween "whatever the current value is" towards?
]  <Sirp>	Jetrel_: yes exactly
  <Sirp>	and you can specify any number of parameters and they can be built-in or user-defined properties.
[21:35:25]  <Jetrel_>	Sirp:  note that it's 3 "commands", so you'll need square brackets wrapping it
[21:35:34]  <Jetrel_>	Sirp:  sounds ... really really nice.
[21:36:10]  <Sirp>	and duration is the only mandatory parameter for the third argument (well okay even it defaults but you probably want to specify it) but there are a bunch of options you can provide
[21:36:23]  <Sirp>	{on_process: null|commands, on_complete: null|commands, name: null|string, easing: null|string|function(decimal)->decimal, duration: null|int, replace_existing: bool|null}