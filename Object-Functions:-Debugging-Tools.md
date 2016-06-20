  * {{{ benchmark(expr) }}}: Executes expr in a benchmark harness and returns a string describing its benchmark performance
  * {{{ debug(...) }}}: outputs arguments to the console
  * {{{ debug_chart(string id, decimal value) }}}: plots a sample in a graph
  * {{{ debug_console() }}}: provides an interactive debugging console. Can also be opened with ctrl-d.
  * {{{ debug_fn(msg, expr) }}}: evaluates and returns expr. Will print 'msg' to stderr if it's printable, or execute it if it's an executable command.
  * {{{ debug_rect(int x, int y, (optional)int w=1, (optional) int h=1) }}} -> Draws, for one frame, a rectangle on the level
  * {{{ dump(x) }}}: Equivalent to {{{debug_fn(x, x)}}}. Essentially a no-op code-wise, it prints whatever x is to console and returns x.
  * {{{ dump2(x, y) }}}: Equivalent to {{{debug_fn([x, y], y)}}}. Like {{{dump()}}}, dump2 is also a no-op for your logic. However, now you can include an identifying string before the stuff to be dumped so you can actually tell which dump function is dumping what data.
  * {{{ performance() }}}: returns an object with current performance stats
  * {{{ plot_x(int x) }}}: plots a vertical debug line at the given position
  * {{{ plot_y(int x) }}}: plots a horizontal debug line at the given position
  * {{{ pp(_) }}}: **Removed in 1.4 in favour of lib.debug.pp.** Pretty-print. Returns a human-readable string describing the data structure passed in. Despite the name, does not actually *print* the string. Lossy, abbreviates long lists/maps, doesn't expand many objects. Does indentation. Was designed to, where debug() shows you the //data// of a structure, show you the //structure// of the structure.
  * {{{ objects_known_to_gc() -> [objects] }}}: Return a list of all objects. Can be compared to level.chars to detect memory leaks and profile lifetimes.
  * {{{ report() }}}: Write a key and a value into [custom] in the stats.
  * {{{ instrument(string name, commands ffl) -> int }}}: Has no effect on the ffl passed in, but prints how long it took to run. (Search for "\nInstrument:" to find the output.)

