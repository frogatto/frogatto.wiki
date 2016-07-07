Anura is a general-purpose 2D engine, which grew out of our work on "Frogatto and Friends", a 2D, pixel-art based platformer title.  Whilst the engine has some very nice amenities for pixel-art (and some built-in conveniences for platformers), it's suitable for any 2D game, and has some support for non-animated vector art.  It's currently being used, amongst other things, for a deck-building card game called "Argentum Age" (featuring hi-def art evocative of Magic: The Gathering), and a hex-tile-based tactical game called "Wesnoth 2";  these are cited merely to give a general sense of what the engine is capable of.

Originally Anura was a purpose-built engine only capable of running Frogatto, but as we neared the first public release of Frogatto, it was plain to us that the engine was already sufficiently general-purpose that we could write other sorts of games (not just platformers) without any engine modifications.  We made a few of these as little weekend projects, and decided to make a formal way to separate these individual packs of content+scripts needed to drive an individual game, which we decided to call **modules**.

### What are Modules?
A **module** is a self-contained folder which has everything needed to run an individual game in Anura.  Thus, **if you want to make a game in anura, you want to make a "module".**  Strictly-speaking, they don't have to be self-contained; modules can be split into multiple, separate parts, and can depend on other ones.  We use this in Frogatto to put some very common math functions outside of Frogatto, in a general code library.  Modules can also depend on an entire game-module, allowing you to use them to make "add-ons" to an existing game like Frogatto (such as additional levels or so on).


### Getting Anura:
Anura has [its own github page](https://github.com/anura-engine/anura/), where you can download the latest version of the source tree.  **One gotcha: grab the `trunk` branch, not `master`**.  Anura can be built from source, or you can download one of our [prebuilt binaries](https://github.com/anura-engine/anura/wiki/Prebuilt-Binaries) and drop it into a copy of the source tree.  There are more specific/up-to-date instructions on that page.  Anura alone should be all you need to develop a game; however you may find it extremely helpful to use other Anura modules (such as Frogatto) as a reference.


### Creating your Module:

So to start off with, the first step you'd take to make a module is to run the following on the command-line:
```
anura --utility=create_module yourModuleName
```

This will create a new module, with whatever name you specify; your specific name will be used on both the folder containing the whole module, and will also be used inside the `module.cfg` file inside it, which contains some metadata.  **The name you pick should be suitable for use as a variable in a programming language**, because it will be used as one; most importantly, avoid having spaces in the name.  Don't worry - you can provide a nice, prettier, human-readable name inside the `module.cfg` file (for example, Frogatto uses `frogatto` as the module name, and `Frogatto & Friends` as the 'pretty' title, which would get used anywhere inside the game (or a website) where we wanted to call out the name to the player (such as a list of add-ons or downloadable games).

This module folder will be created inside your anura folder;  it's the one with your anura.exe - specifically, the anura folder has a modules folder inside it.  So if you create a new module called `my_game`, you should expect to see a new folder show up at `anura/modules/my_game`.