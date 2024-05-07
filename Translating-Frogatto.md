Hello! Thank you for your interest in translating Frogatto & Friends to your language.


## Translator's Guide

To get started, we recommend using [Poedit](https://poedit.net/) and opening one of the files in the [`locale/` folder](https://github.com/frogatto/frogatto/tree/master/locale) in Frogatto. They're labeled by short code there, so Spanish is `es`, French is `fr`, etc.

If you've got the Steam version, you can find your local copy by right-clicking the game in your library and selecting manage → browse local files.

<div align=center>
  <img src=https://github.com/frogatto/frogatto/assets/862627/777cc606-d28a-40c3-a110-0cec586dedb5 width=39.4%>
</div>

Then, the `locale/` folder is in `modules/frogatto4/locale/`.

<div align=center>
  <img src=https://github.com/frogatto/frogatto/assets/862627/e3a40f27-8aa1-4552-8b30-feca66b85e40 width=65%>
</div>

Changes you make will show up when you restart the game.

To submit your changes, you can work through Github to submit a pull request or send us the files in the translations channel of [our Discord](https://discord.gg/fzN9c5zncA). Please don't hesitate to drop by and say "hello" - we'd love to hear from you, and we can answer any questions you might have about the source text or the technical process. :slightly_smiling_face: Speakers of all skill levels are welcome!


## Programmer's Guide

The system we use for [[translating Frogatto]] is called [`gettext`](https://www.gnu.org/software/gettext/manual/html_node/Overview.html). 
 Gettext works via a series of steps — ultimately resulting in a set of mappings from "an original english line of text" to "a line of text in the desired language".

* First, a step in our build process (`po/Makefile`) triggers a script that we wrote, called `msgmerge`, which scans through our engine and our game, seeking out "translatable strings".  Not all strings are meant to be translated — many strings are internal values the player never sees directly; it's only the stuff that appears on-screen that we want to have translated between languages.  We indicate which is which, inside the game, by using a different delineation — normally most programming languages (whether C++ for our engine, or FFL for our game module) use quote marks, like so: `"Quoted strings"` or `'Quoted strings'`.  In order to indicate that a string is a special one we specifically want translated, we instead use `~curly strings~` for the FFL files in the game module's `.cfg` files, or `_("quoted strings")` in the Anura engine's `.cpp` files.

* This script creates or updates a series of `.po` files in the game module (frogatto's) `locale/` folder.   These `.po` files contain a set of matched pairs; the original string, and what we want the translation to be.

* The aforementioned [Poedit](https://poedit.net/) is a website app you can use to open and edit these files with a GUI.

* Upon launching the game, the engine will intake these files, and use the replacement translated strings in place of the original english strings.

### Details:

To generate the `.po` files, and the `.pot` file they depend on, we have a Makefile in the [`po/`](https://github.com/frogatto/frogatto/tree/master/po) folder. On a Linux with `make`, `gettext` and `python3` installed; you run `make update-pot` and then `make update-po` to update the translation files. This pulls out the translatable strings with a regex in [`utils/make-pot.sh`](https://github.com/frogatto/frogatto/blob/master/utils/make-pot.sh).

Anura no longer requires a recompilation step, but reads the .po files directly on load now.