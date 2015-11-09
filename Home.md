![Frogatto Banner Image](http://www.frogatto.com/images/banner-ad-frogatto-huge.png)
##Welcome to the Frogatto wiki!
This wiki provides documentation for the Git version of Frogatto. (Documentation for past versions is, unfortunately, not available.) If you are looking for the latest stable release, forums, and news, please visit **<http://www.frogatto.com/>**. Enjoy the game!

**[SEARCH ALL DOCUMENTATION](https://www.google.com/cse/publicurl?cx=000115727618772711016:hkzy3hz60xc)**

## For Players
* **[Game Controls](Game-Controls)**	— You can access the in-game editor at any time by pressing ctrl-e. See more controls in the page.
* **[General FAQ](General-FAQ)** — General questions and known issues of interest to players.

## For Developers
Frogatto is built on an engine called [Anura](https://github.com/anura-engine/anura), which provides its own markup language, **FSON**, its own logic language, **FFL**, and comes with its own graphical level-editor.  It even comes with a lightweight, built-in code editor (accessible from inside the level editor).

#### Overview
* **[General Game Making Intro](General-Game-Making-Intro)** — So, you want to work in the Frogatto engine? Read this first.
* **[General Game Making FAQ](General-Game-Making-FAQ)** — How to approach general things like scripting and blitting in frogatto's engine.
* **[Game Object Programming Guide](Game-Object-Programming-Guide)** — A handy walkthrough on making new objects.
* **[Developer Utilities](Developer-Utilities)** — Utilities that come with the game and are useful for a variety of purposes.

#### The FFL Programming Language
Anura has its own pure-functional programming language called the **Frogatto Formula Language**, or simply, **FFL**.  This is a list of the core engine concepts/features.
* **[A Gentle Introduction to FFL](https://github.com/frogatto/frogatto/wiki/A-Gentle-Introduction-to-Frogatto-Formula-Language)** — a straightforward overview of both FFL, and how to wire together a simple test game in Anura
* **[FFL-FAQ](FFL-FAQ)** — Frequently Asked Questions
* **[Conditionals](Conditional-Code-Evaluation)** — if/else, switch, and other control-flow statements
* **[Variables](How-to-make-Variables,-or-what-we-call-"Properties")** — a quick writeup on how to store data
* **[Data Types](Data-Types)** — how variables, containers, and functions are expressed
* **[FFL Type System](http://www.frogatto.com/forum/index.php?topic=533.0)** — How variable types work in FFL

###### Advanced FFL Topics
* **[FFL Classes](Ffl-classes)** — Lightweight data structures which combine data and related functions
* **[List Comprehensions](List-Comprehension)** — A shortcut for taking a list of items, filtering it down to a subset of them, and running some code on each item.


#### Anura API Reference
When writing code in FFL, you have access to a wide library of engine-supplied functions.  This lists what's available, and in what context:
* **[Object Events](Object-Events)** — An object's engine-fired events.
* **[Object Functions](Object-Functions)** — The calls available to an object. This is the core of FFL.
* **[Object Properties](Object-Properties)** The many values an object has.
* **[Level Variables](level)** — Values in the level variable.

#### Miscellaneous Engine Reference
A collection of various documents describing data formats and so on for different parts of the engine. 
* **[Audio and Image File Formats](Audio-and-Image-File-Formats)** — What formats (and special rules) our Image and Audio files must conform to.
* **[Creating Tilesets](Creating-Tilesets)** — How to make tiles for use in the level editor.
* **[Debugging Utilities](Debugging-Utilities)** — Tools to diagnose why things you're writing aren't working right.


#### Legacy
Stuff we should probably remove - I'm collecting it here to have a once-over before we delete the pages in question.  These refer to engine features which have been either heavily deprecated, or completely removed, in the latest version of Anura.  Don't use any of the features referenced here, for obvious reasons.
* **[GUI FML](GUI-FML)** — How to make and edit the heads-up display, such as the coin and health counters.
