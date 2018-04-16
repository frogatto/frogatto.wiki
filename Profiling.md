A common problem game developers will run into is stuff running too slowly.  Anura has a few different tools designed to help you determine how much processing time, and how much memory various operations are taking.

At the heart of this, we have a few tools that bring up live bar and pyramid graphs of how much time everything is taking.  These are brought up by pressing function keys - `f7` will bring up a graph of processing time, and `f8` will bring up a graph of memory usage.

### Processing graph

Pressing `f7` brings up the processing graph. The graph is a series of vertical bars, each one representing how the game consumed processing resources on that individual frame.  Each one is split into four sections, and each one can be clicked on to bring up further details for that individual frame.  A white bar indicating the "expected time for a frame" crosses the chart through the middle - any bar peaking over the top is eating more time than than expected, and hence, dropping the frame rate below 60fps.  A slight bit of wobble over-and-below is normal, but large spikes (i.e. more than halfways over the bar) are something indicating a performance problem.

At the top-most level, everything is split into four separate sections; a yellow section indicating how long each frame took to draw, a red section indicating how long the FFL and engine code took to execute, a (tiny) green bar indicating how long garbage-collection took, and finally a grey section indicating "free time left over" after the game finished producing a frame.   Once it's done with a frame, our engine stops churning and goes into sleep mode until the scheduled start of the next frame, in order to save CPU time (and thus, laptop/mobile battery usage).

When you click on a given section, a pyramid graph will appear below the bar graph.  Each individual section can be drilled into by left-clicking on it to break that individual section into more detail.  If you right click, you'll "drill out" or "drill back" to a higher overview level.

When you mouse over a given item, it will reveal a line at the very top of the pyramid graph.  **This line will show the exact line of code which is eating all that time**.   Note that this only goes up to the limits of detail to which we're profiling.

Because profiling requires us to actually *measure* how much time each line of code eats up (by effectively inserting calls before/after it to measure the time), it would be prohibitively expensive for the engine to automatically do this.  Because of this, it will, by default, only drill down to a high level of detail, going after the top-level commands in the file in question.

To get more detail, you can use the following command to make the engine get additional detail on suspect calls, which will allow you to drill further in the pyramid graph:  `instrument('some_id', expression)`  This will make the expression contained in the second parameter (which will still be evaluated as usual) appear in the pyramid chart using the id given in the first parameter.

There is also `instrument_command('some_id', expression)` which has the same format but can only be used if the expression results in a command, and if so it will also profile the time the command takes to execute.

### Memory Graph
Pressing `f8` will bring up a bar graph indicating how much memory is being used for various purposes like textures, sounds, level data, etc.  Individual frames can be scrolled over to change the textual readout (the one that indicates what memory's being used for what), but you can't drill into individual sections like you can with the processing graph.

### Profile CLI Option
We also have a sampling profiler - instead of actually attaching a "we're starting this command, let's record the timestamp when it started, and now record the timestamp when it finishes" command before anything we're interested in getting info on, a sampling profiler will periodically check the current code being run, and see which command is being executed - by doing this an enormous number of times (tens of thousands) during a single run of the game, this can build a statistical map of which functions are eating up a lot of time.  If a particular function is really slowing down the game, odds are very strong that it will occupy the lion's share of such a profile.

`--profile` - dumps a much more detailed recording of what was consuming what amount of processing time to the console. This is done when the game exits. You can do `--profile=output_file` to dump this to a file named `output_file` instead.
