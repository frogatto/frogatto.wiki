###### String Manipulation
* `compress(string, (optional) int compression_level)`: Compress the given string object. Compression_level is an integer between -1 and 9 inclusive. -1 is automatic. 0 is least compression, 9 is most compression. This is mostly useful for long strings, as the compression does have some overhead.
* `decompress(expr)`: Tries to decompress the given object, returns the data if successful.
* `regex_match(string, regex_string) -> string`: Returns the matched string if no capture groups specified, a list of matches if capture groups are specified in the regex, or null if the whole string does not match the regex. Note that the *whole* string must match for *any* capture groups to match. This is counter to most implementations where you do not have to match the whole string, but may instead match a subsection of it.
* `regex_replace(input_string, regex_string, replacement_string) -> output_string`: Replace anything the regex_string matches matches with the replacement_string. Note that backslashes themselves may need to be backslash-escaped when used in .cfg files, as the first backslash will be used to escape the FSON data structure, and only the second will be seen by the regex engine. This doesn't apply in the debug console, because you're not inside a FSON string there. So, on the debug console it's `regex_replace('blah a + 3', '\+', 'x')`, while in FSON code it's `regex_replace('blah a + 3', '\\+', 'x')`. For more details on the regex syntax itself, https://regexr.com/ is probably a good site to poke around on.
* `split(string, deliminator)`: Returns a list of strings separated by the deliminator string. eg, `split('test.cfg','.')` gives `['test', 'cfg']`
* `translate(str)`: returns the translated version of the given string

###### Clipboard Management
* `get_clipboard_text()`: Get whatever's been copied to the clipboard. See also set_clipboard_text().
* `set_clipboard_text(str x)`: Equivalent of copying some text to the clipboard. Ctrl-c for FFL. See also get_clipboard_text().

###### Text Display
* `text(string text, (optional)string font='default', (optional)int size=2, (optional)bool centered=false)` — adds text for the current object. Frogatto proxies this through the text_controller for more control. Uses a bitmap font, if you want a vector-based font use `textv()`.
* `textv(object, text_map, ...)` — Adds text objects to the object. `object` format: ` {text:<string>, align: "left|right|center", size:<n>, rect:[x,y,w,h]}`. Uses a vector font instead of a bitmap font like `text()` does.
* `clear_textv(object)` — Clears all the custom text from the object
