* `get_all_files_under_dir(path)` — Returns a list of all the files in and under the given directory
* `get_document(string filename)` — Return a reference to the given JSON document. Compliments `set_document(string, data)`.
* `get_files_in_dir(path)` — Returns a list of the files in the given directory
has the given label. The engine will throw an error and halt if the object can't be found.
* `write_document(string, map)` — String is a file name, and map is a standard FFL map of data. Writes the data to a file. The string should not be a path. Can be retrieved with `get_document(string)`.
