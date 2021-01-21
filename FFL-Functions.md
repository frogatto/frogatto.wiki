  *  abs(value) -> value : evaluates the absolute value of the value given
  *  acos(x) : Standard arc cosine function.
  *  acosh(x) : Standard arc hyperbolic cosine function.
  *  addr(obj) : Provides the address of the given object as a string. Useful for distinguishing objects
  *  angle(x1, y1, x2, y2) -> int : Returns the angle, from 0°, made by the line described by the two points (x1, y1) and (x2, y2).
  *  angle_delta(a, b) -> int : Given two angles, returns the smallest rotation needed to make a equal to b.
  * apply_delta(instance, delta)
  *  asin(x) : Standard arc sine function.
  *  asinh(x) : Standard arc hyperbolic sine function.
  *  atan(x) : Standard arc tangent function.
  *  atan2(x) : Standard two-param arc tangent function (to allow determining the quadrant of the resulting angle by passing in the sign value of the operands).
  *  atanh(x) : Standard arc hyperbolic tangent function.
  *  auto_update_info() : get info on auto update status
  *  back(list) : gives the last element of a list, or null for an empty list
  *  back_or_die(list) : gives the last element of a list, or die for an empty list
  *  benchmark(expr) : Executes expr in a benchmark harness and returns a string describing its benchmark performance
  * bind(fn, args...)
  *  bind_closure(fn, obj) : binds the given lambda fn to the given object closure
  * bind_command(fn, args..)
  *  bool(value) -> bool : converts the value to a boolean
  *  call(fn, list) : calls the given function with 'list' as the arguments
  *  choose(list, (optional)scoring_expr) -> value : choose an item from the list according to which scores the highest according to the scoring expression, or at random by default.
  *  clamp(numeric value, numeric min_val, numeric max_val) -> numeric : Clamps the given value inside the given bounds.
  * compile_lua(str)
  *  compress(string, (optional) compression_level) : Compress the given string object
  *  console_output_to_screen(bool) -> none : Turns the console output to the screen on and off
  *  construct(string typename, arg) : construct an object with the given typename
  *  cos(x) : Standard cosine function.
  *  cosh(x) : Standard hyperbolic cosine function.
  *  count(list, expr) : Returns an integer count of how many items in the list 'expr' returns true for.
  *  create_cache(max_entries=4096) : makes an FFL cache object
  *  create_cache(max_entries=4096) : makes an FFL cache object
  *  create_graph_from_level(level, (optional) tile_size_x, (optional) tile_size_y) -> directed graph  : Creates a directed graph based on the current level.
  *  debug(...) : outputs arguments to the console
  *  debug_dump_textures(string dir, string name=null) : dump textures to the given directory
  * debug_object_info(string) -> give info about the object at the given address
  *  decimal(value) -> decimal : converts the value to a decimal
  *  delay_until_end_of_loading(string) : delays evaluation of the enclosed until loading is finished
  *  dialog(obj, template) : Creates a dialog given an object to operate on and a template for the dialog.
  * directed_graph(list_of_vertexes, adjacent_expression) -> a directed graph
  *  dump(msg[, expr]) : evaluates and returns expr. Will print 'msg' to stderr if it's printable, or execute it if it's an executable command.
  * edit_and_continue(expr, filename)
  *  eval(str, [arg]) : returns the result of evaluating the given string as an FFL expression, or null if error parsing formula
  * eval_lua(str)
  *  eval_no_recover(str, [arg]) : returns the result of evaluating the given string as an FFL expression
  *  eval_with_timeout(int time_ms, expr) : evals expr, but with a timeout of time_ms. This will not pre-emptively time out, but while expr is evaluating, has_timed_out() will start evaluating to true if the timeout has elapsed.
  *  exp(x) : Calculate the exponential function of x, whatever that means.
  * file_backed_map(string filename, function generate_new, map initial_values)
  *  flatten(list) : Returns a list with a depth of 1 containing the elements of any list passed in.
  *  float_array(list) -> callable : Converts a list of floating point values into an efficiently accessible object.
  * fold(list, expr, [default]) -> value
  *  generate_uuid() -> string : generates a unique string
  *  get_all_files_under_dir(path) : Returns a list of all the files in and under the given directory
  *  get_cookie() -> none : Returns the preferences user_data
  *  get_document(string filename, [enum {'null_on_failure', 'user_preferences_dir'}] flags) : return reference to the given JSON document. flags can contain 'null_on_failure' and 'user_preferences_dir'
  *  get_files_in_dir(path) : Returns a list of the files in the given directory
  *  get_modified_object(obj, commands) -> obj : yields a copy of the given object modified by the given commands
  *  get_module_args() -> callable : Returns the current module callable environment
  *  handle_errors(expr, failsafe) : evaluates 'expr' and returns it. If expr has fatal errors in evaluation, return failsafe instead. 'failsafe' is an expression which receives 'error_msg' and 'context' as parameters.
  *  has_timed_out() : will evaluate to true iff the timeout specified by an enclosing eval_with_timeout() has elapsed.
  *  head(list) : gives the first element of a list, or null for an empty list
  *  head_or_die(list) : gives the first element of a list, or die for an empty list
  *  hypot(x,y) : Compute the hypotenuse of a triangle without the normal loss of precision incurred by using the pythagoream theorem.
  *  index(list, value) -> index of value in list : Returns the index of the value in the list or -1 if value wasn't found in the list.
  *  inspect_object(object obj) -> map : outputs an object's properties
  *  int(value) -> int : converts the value to an integer
  *  keys(map|custom_obj|level) -> list : gives the keys for a map
  *  lower(s) -> string : lowercase version of string
  *  mapping(x) : Turns the args passed in into a map. The first arg is a key, the second a value, the third a key, the fourth a value and so on and so forth.
  *  max(args...) -> value : evaluates to the maximum of the given arguments. If given a single argument list, will evaluate to the maximum of the member items.
  * md5(string) ->string
  *  median(args...) -> value : evaluates to the median of the given arguments. If given a single argument list, will evaluate to the median of the member items.
  *  min(args...) -> value : evaluates to the minimum of the given arguments. If given a single argument list, will evaluate to the minimum of the member items.
  *  mix(x, y, ratio) : equal to x*(1-ratio) + y*ratio
  *  orbit(x, y, angle, dist) -> [x,y] : Returns the point as a list containing an x/y pair which is dist away from the point as defined by x and y passed in, at the angle passed in.
  *  overload(fn...) : makes an overload of functions
  * path_cost_search(weighted_directed_graph, src_node, max_cost) -> A list of all possible points reachable from src_node within max_cost.
  *  plot_path(level, from_x, from_y, to_x, to_y, heuristic, (optional) weight_expr, (optional) tile_size_x, (optional) tile_size_y) -> list  : Returns a list of points to get from (from_x, from_y) to (to_x, to_y)
  *  query(object, str) : evaluates object.str
  *  query_cache(ffl_cache, key, expr) : 
  *  range([start, ]finish[, step]) : Returns a list containing all numbers smaller than the finish value and and larger than or equal to the start value. The start value defaults to 0.
  * rects_intersect([int], [int]) ->bool
  *  regex_match(string, re_string) -> string : returns null if not found, else returns the whole string or a list of sub-strings depending on whether blocks were demarcated.
  *  regex_replace(string, string, string) -> string : Unknown.
  *  remove_from_map(map, key) : Removes the given key from the map and returns it.
  *  reverse(list) : reverses the given list
  *  rotate_rect(int|decimal center_x, int|decimal center_y, decimal rotation, int|decimal[8] rect) -> int|decimal[8] : rotates rect and returns the result
  *  seed_rng() -> none : Seeds the peudo-RNG used.
  *  set_cookie(data) -> none : Sets the preferences user_data
  *  set_user_details(string username, (opt) string password) -> none : Sets the username and password in the preferences.
  *  sha1(string) -> string : Returns the sha1 hash of the given string
  *  short_array(list) -> callable : Converts a list of integer values into an efficiently accessible object.
  *  showModal(dialog) : Displays a modal dialog on the screen.
  * shuffle(list) - Returns a shuffled version of the list. Like shuffling cards.
  *  sign(value) -> value : evaluates to 1 if positive, -1 if negative, and 0 if 0
  *  sin(x) : Standard sine function.
  *  singleton(string typename) : create a singleton object with the given typename
  *  sinh(x) : Standard hyperbolic sine function.
  *  solid(level, int x, int y, (optional)int w=1, (optional) int h=1, (optional) bool debug=false) -> boolean : returns true iff the level contains solid space within the given (x,y,w,h) rectangle. If 'debug' is set, then the tested area will be displayed on-screen.
  * solid_grid(level, int x, int y, int w, int h, int stride_x=1, int stride_y=1, int stride_w=1, int stride_h=1)
  *  sort(list, criteria) : Returns a nicely-ordered list. If you give it an optional formula such as 'a>b' it will sort it according to that. This example favours larger numbers first instead of the default of smaller numbers first.
  *  sqrt(x) : Returns the square root of x.
  *  static_typeof(expression) -> string : yields the statically known type of the given expression
  *  sum(list[, counter]) : Adds all elements of the list together. If counter is supplied, all elements of the list are added to the counter instead of to 0.
  *  switch(value, case1, result1, case2, result2 ... casen, resultn, default) -> value : returns resultn where value = casen, or default otherwise.
  *  tan(x) : Standard tangent function.
  *  tanh(x) : Standard hyperbolic tangent function.
  *  time() -> date_time : returns the current real time
  *  transform(list,ffl) : calls the ffl for each item on the given list, returning a list of the results. Inside the transform v is the value of the list item and i is the index. e.g. transform([1,2,3], v+2) = [3,4,5] and transform([1,2,3], i) = [0,1,2]
  *  trigger_debug_garbage_collection() : trigger an FFL garbage collection with additional memory usage information
  *  trigger_garbage_collection() : trigger an FFL garbage collection
  *  typeof(expression) -> string : yields the statically known type of the given expression
  *  types_compatible(string a, string b) ->bool : returns true if type 'b' is a subset of type 'a'
  *  unique(list) : returns unique elements of list
  *  unzip(list of lists) -> list of lists : Converts [[1,4],[2,5],[3,6]] -> [[1,2,3],[4,5,6]]
  * update_object(target_instance, src_instance)
  *  user_preferences_path() -> string : Returns the users preferences path
  *  values(map) -> list : gives the values for a map
  *  wave(int) -> int : a wave with a period of 1000 and height of 1000
  * weighted_graph(directed_graph, weight_expression) -> a weighted directed graph
  *  write_document(string filename, doc) : writes 'doc' to the given filename
  * zip(list1, list2, expr=a+b) -> list
