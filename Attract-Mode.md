We're building some provisional support for an arcade-style "attract mode" in frogatto; this document is meant to capture some IRC conversations about it so the relevant info doesn't get lost in the archives.

<Sirp>	yeah. The main thing is if you edit the level you are then committed to re-doing any attract mode for that level
<Sirp>	same as if you edit any creature behavior in the level
<Sirp>	the first problem can be solved by having a static level that is just designed for attract mode and isn't necessarily actually in the game

<Sirp>	Jetrel_: so just make the level, set up a command that records input every frame and then at some point dumps the input to a file
<Sirp>	and then a controller which reads input from a file and uses it to set level.player.control_lock every frame

<Sirp>	write_document(string filename, doc): writes 'doc' to the given filename
<Sirp>	get_document(string filename, [enum {'null_on_failure', 'user_preferences_dir'}] flags): return reference to the given JSON document. flags can contain 'null_on_failure' and 'user_preferences_dir'"
<Sirp>	NB write_document() can only write to the user preferences directory. So then you have to move the file across to the repository

<Sirp>	Jetrel_: so btw using get_document() / write_document() you can do full reading/writing of JSON data as well as things like classes (not objects though). It even handles classes with circular references and the like