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

The system we use for [[translating Frogatto]] is called [`gettext`](https://www.gnu.org/software/gettext/manual/html_node/Overview.html). The way it works for us is that Anura, our engine, reads the various `.po` files in the module `locale/` folder. It uses these as a dictionary to look up the translatable `~curly strings~` in the source `.cfg` files, or `_("quoted strings")` in Anura's `.cpp` files. Plain `"Quoted strings"`, single or double, are not translated.

To generate the `.po` files, and the `.pot` file they depend on, we have a Makefile in the [`po/`](https://github.com/frogatto/frogatto/tree/master/po) folder. On a Linux with `make`, `gettext` and `python3` installed; you run `make update-pot` and then `make update-po` to update the translation files. This pulls out the translatable strings with a regex in [`utils/make-pot.sh`](https://github.com/frogatto/frogatto/blob/master/utils/make-pot.sh).

Anura no longer requires a recompilation step, but reads the .po files directly on load now.