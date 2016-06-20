###### String Manipulation
* `compress(string, (optional) compression_level)`: Compress the given string object
* `decompress(expr)`: Tries to decompress the given object, returns the data if successful.
* `regex_match(string, re_string) -> string`: returns null if not found, else returns the whole string or a list of sub-strings depending on whether blocks were demarcated.
* `regex_replace(string, string, string) -> string`: Unknown.
* `split(string, deliminator)`: Returns a list of strings separated by the deliminator string. eg, `split('test.cfg','.')` gives `['test', 'cfg']`
* `translate(str)`: returns the translated version of the given string

###### Clipboard Management
* `get_clipboard_text()`: Get whatever's been copied to the clipboard. See also set_clipboard_text().
* `set_clipboard_text(str x)`: Equivalent of copying some text to the clipboard. Ctrl-c for FFL. See also get_clipboard_text().

###### Text Display
* `text(string text, (optional)string font='default', (optional)int size=2, (optional)bool centered=false)` — adds text for the current object. Frogatto proxies this through the text_controller for more control. Uses a bitmap font, if you want a vector-based font use `textv()`.
* `textv(object, text_map, ...)` — Adds text objects to the object. `object` format: ` {text:<string>, align: "left|right|center", size:<n>, rect:[x,y,w,h]}`. Uses a vector font instead of a bitmap font like `text()` does.
* `clear_textv(object)` — Clears all the custom text from the object
