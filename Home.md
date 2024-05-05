![Frogatto Banner Image](http://frogatto.github.io/frogatto/images/wiki-banner.png)
This wiki provides documentation for the latest, in-development version of Frogatto. (For the old 1.3 release which is currently floating around the net, rewind this wiki repo to 2012 using Git.) If you are looking for the latest stable release, Discord, and news, please visit **<http://www.frogatto.com/>**. Enjoy the game!

**[SEARCH ALL DOCUMENTATION](https://www.google.com/cse/publicurl?cx=000115727618772711016:hkzy3hz60xc)**

## For Players
* **[Game Controls](Game-Controls)**	— You can access the in-game editor at any time by pressing ctrl-e. See more controls in the page.
* **[General FAQ](General-FAQ)** — General questions and known issues of interest to players.

## For Developers
Frogatto is built on an engine called [Anura](https://github.com/anura-engine/anura), which provides its own markup language, **FSON**, its own logic language, **FFL**, and comes with its own graphical level-editor.  It even comes with a lightweight, built-in code editor (accessible from inside the level editor).

## For Translators
We use [`gettext`](https://www.gnu.org/software/gettext/manual/html_node/Overview.html) for [translating Frogatto]. If you'd like to help get the game into your language, swing by the [#translations channel on our Discord](https://discord.gg/fzN9c5zncA) and get in touch! See the [translating Frogatto] wiki page here for the technical details of how we do it.

### Getting a Dev Build
The easiest way to get a dev build is to [follow this tutorial](Getting-a-Developer-Build); you'll get a copy of the engine which auto-updates itself.  

If you're actually interested in modifying the engine, or know your way around the commandline, you might care to try compiling, yourself.  We have compilation tutorials for [Windows](https://github.com/anura-engine/anura/wiki/Building-On-Windows), [Mac](Compiling-Frogatto-on-Mac-OS-X), [iOS](Compiling-Frogatto-on-iOS), and [Android](Compiling-Frogatto-on-Android).  We also have [pre-built binaries](https://github.com/anura-engine/anura/wiki/Prebuilt-Binaries) for most platforms.

#### Overview
* **[General Game Making Intro](General-Game-Making-Intro)** — So, you want to work in the Frogatto engine? Read this first.
* **[General Game Making FAQ](General-Game-Making-FAQ)** — How to approach general things like scripting and blitting in frogatto's engine.
* **[Developer Utilities](Developer-Utilities)** — Utilities that come with the game and are useful for a variety of purposes.

#### The FFL Programming Language
Anura has its own pure-functional programming language called the **Frogatto Formula Language**, or simply, **FFL**.  This is a list of the core engine concepts/features.
* **[A Gentle Introduction to FFL](https://github.com/frogatto/frogatto/wiki/A-Gentle-Introduction-to-Frogatto-Formula-Language)** — a straightforward overview of both FFL, and how to wire together a simple test game in Anura
* **[FFL-FAQ](FFL-FAQ)** — Frequently Asked Questions
* **[[Operators]]** — Addition, Subtraction, boolean logic, etc
* **[Conditionals](Conditional-Code-Evaluation)** — if/else, switch, and other control-flow statements
* **[Variables](How-to-make-Variables,-or-what-we-call-"Properties")** — a quick writeup on how to store data
* **[Data Types](Data-Types)** — how variables, containers, and functions are expressed

###### Advanced FFL Topics
* **[FFL Classes](Ffl-classes)** — Lightweight data structures which combine data and related functions
* **[List Comprehensions](List-Comprehension)** — A shortcut for taking a list of items, filtering it down to a subset of them, and running some code on each item.
* **[Caching Expressions](Caching-Expressions)** — How to optimize repeated, expensive evaluations of the same expressions.

#### Engine Reference
###### FFL API Reference
FFL provides a number of built-in variables and properties you can read and modify to alter the game state; it also provides 'events' which are triggers you can use to run your game code in response to things happening in the game's physics/etc engine, whether it's merely running code every frame, triggering something when an object is first added, etc.

* **[Object Events](Object-Events)** — An object's engine-fired events.
* **[Object Properties](Object-Properties)** The many values an object has.
* **[Level Variables](level)** — Values in the level variable.

When writing code in FFL, you have access to a wide library of engine-supplied functions.  This lists what's available, and in what contexts:
* **[[Object Functions: Object Manipulation and Generic FFL Tools]]** — A large collection of general functions for modifying objects or evaluating chunks of code in various contexts
* **[[Object Functions: Level and Object Manipulation]]** — A large collection of varied functions for manipulating levels and objects on them
* **[[Object Functions: Sound]]** — tools for controlling the playback of sound or music.
* **[[Object Functions: Cutscenes and Level Loading]]** — tools for dialogue, and loading/saving/pausing levels.
* **[[Object Functions: Math, Trigonometry, and Geometry]]** — basic math functions, as well as some unusual convenience functions we've written
* **[[Object Functions: Module Management]]** — our package-management system for self-contained games (or asset/code libraries) written for Anura
* **[[Object Functions: List Manipulation and Control Flow]]** — a large collection of tools to edit/combine/alter lists
* **[[Object Functions: Debugging Tools]]** — tools for introspection on game state
* **[[Object Functions: Typecasting and Type Introspection]]** — tools for casting between types, and querying what kind of data a property/variable is.
* **[[Object Functions: A–Star Pathfinding]]** — Tools for finding the shortest path along a tileset
* **[[Object Functions: String Manipulation]]** — Tools for modifying strings and displaying text
* **[[Object Functions: File Manipulation]]** — Tools for directly writing to files

* **[Object Functions](Object-Functions)** — A collection of uncategorized stuff, mostly user-defined libraries


###### Anura Data Formats
* **[Creating Tilesets](Creating-Tilesets)** — How to make tiles for use in the level editor.
* **[Using our Tileset Generation Script](MakeTileset)** — a script for auto-generating the predefined single-tile-pattern combinations
* **[Creating Parallax Backgrounds](Background-Markup)** — How to wire in scrolling, parallax backgrounds
* **[[Palette-Shifting]]** — Altering game-art by changing its colors programmatically

###### Core Engine Concepts
* **[Editor](Editor)** — how to use Anura's Level Editor
* **[Collision Detection and Handling](Collision-Detection-and-Handling)** — implementing behavior that triggers when objects collide with each other or terrain 

###### Miscellaneous Engine Reference
A collection of various documents describing data formats and so on for different parts of the engine. 
* **[Audio and Image File Formats](Audio-and-Image-File-Formats)** — What formats (and special rules) our Image and Audio files must conform to.
* **[[Hex Tile Support]]** — support for [Battle for Wesnoth](http://www.wesnoth.org)-style hex tiles.
* **[Command Line Options](Command-Line-Options)** — a list of what Anura responds to
* **[Repeating Segmented Levels](Creating-Repeating-Arcade-Levels)** — as seen in the 'arcade' segment of Frogatto.
* **[[Custom-drawing-with-uv-mapping]]** — How to deform sprites from their normal, rectangular shape
* **[Debugging Utilities](Debugging-Utilities)** — Tools to diagnose why things you're writing aren't working right.
* **[Profiling Utilities](Profiling)** — Tools to diagnose why things are running slowly.
* **[Developer Utilities](Developer-Utilities)** — The `query` tool, which allows mass-modification of level (or game) data, and a tool to export images of a level's layout for external use.
* **[[Module-Server-FFL-API]]** — Anura has an online package-manager for game mods; this is the FFL API for it.
* **[[Relative-Positioning]]** — How to attach one sprite to another, and have it follow the other sprite around automatically.
* **[[Shaders]]** — using advanced OpenGL features for graphical effects
* **[[Stats-System-Developer-Info]]** — using our online usage-statistics tracking
* **[[Utilities]]** — A collection of command-line utilities to aid development

***

#### Scratchpad
A bunch of random articles about various various engine features or whatnot that need to be cleaned up and organized into readable, useful documents.  Stuff that's not ready for primetime.
* [[Adding-Engine-Function-Calls]]
* [[Attract-Mode]]
* [[Frame-Blending-Modes]]
* **[Game Object Programming Guide](Game-Object-Programming-Guide)** — A handy walkthrough on making new objects.
* [[Gotchas-and-Unstated-Assumptions]]
* [[Object-Hosted-Vertex-Shaders]]
* [[Properties-(Object-Variables)]]
* [[Recipes]]
* [[Strict-Mode]]
* [[Style-Guide-for-2014]]
* [[The-Animate-Function]]
* https://frogatto.com/2012/04/24/developing-games-using-the-frogatto-engine-part-1/
* https://frogatto.com/2012/04/28/developing-games-using-the-frogatto-engine-part-2/
* https://frogatto.com/2012/05/15/developing-games-using-the-frogatto-engine-part-3/
* https://frogatto.com/2012/05/05/how-event-handling-in-frogatto-works/
* https://frogatto.com/2012/05/25/a-gentle-introduction-to-frogatto-formula-language/

#### Legacy
Stuff we should probably remove - I'm collecting it here to have a once-over before we delete the pages in question.  These refer to engine features which have been either heavily deprecated, or completely removed, in the latest version of Anura.  Don't use any of the features referenced here, for obvious reasons.
* **[GUI FML](GUI-FML)** — How to make and edit the heads-up display, such as the coin and health counters.
* [[Widgets]]