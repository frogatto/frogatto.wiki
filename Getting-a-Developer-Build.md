If you're interested in making levels (or any sort of content for frogatto), you'll need a running, **up to date** copy of the engine.  As we're adding new things to the game, we very frequently add content that strictly requires new engine features - things which will make the game abort if you're trying to use them on earlier versions of the engine.

In order to get this, you *could* compile the game yourself, but the easiest way to do this is to use a new feature we've built which lets an Anura-driven game automatically update its engine over the internet!

### Downloading the engine:
We've got a game we're openly posting which uses this already - a deck-building card game called Argentum Age.  (Yes, as you may infer, we don't currently have a posted build of Frogatto which can do this; we'll correct that at some point, but for the time being, we can use Argentum Age's build instead.)  Start by downloading it from this website:

http://www.argentumage.com/

Run this game at least once, and let it fully start up, and then quit/exit it.   This will download two things - a brand new copy of the engine, and a brand new copy of the "module" (a game-pack; a folder with all the data/image/etc files needed) for the Argentum Age game.  You don't actually need this module to run Frogatto, but AA is a delightful game that's well worth checking out.

### Getting the Frogatto module:
Just like Argentum Age has, you'll want a "module" for Frogatto.  To get one, clone this repository we're looking at the wiki for, right now:  https://github.com/frogatto/frogatto/

Conveniently, the github repo for Frogatto is the Frogatto module; nothing more, nothing less.  The folder you get when you clone it is exactly what needs to go into the modules folder, and when placed there, it needs to be named `frogatto`.

When you install Argentum Age, it downloads modules to a `dlc` folder somewhere on your hard drive - putting additional modules in there will allow you to run them.  You can find this folder at the following locations:
* Windows — `User(your username)\AppData\Roaming\citadel\dlc`
* Mac — `~/Library/Application Support/citadel/dlc`

Put your copy of the frogatto module in this folder.

### Running the Frogatto module:
Since you downloaded a copy of Argentum Age rather than Frogatto, it will 'preferentially' try to run the Argentum Age module instead of Frogatto's, if it finds it.  This is not hard-coded, it's merely a setting - there's a file called `module.cfg` that configures which game you want the `exe`/`app` to launch.

> Note:  to avoid confusion, it's worth noting that Argentum Age's codename during development was `citadel`, so the module was and remains named `citadel` internally.

##### Finding the `module.cfg` file:
* Windows — `User(your username)\AppData\Roaming\frogatto\dlc\frogatto\module.cfg`
* Mac — `~/Library/Application Support/frogatto/dlc/frogatto/module.cfg`

##### Editing the `module.cfg` file:
Within this file, you'll want to make two changes.

Look for a chunk of text that says `--module=citadel` and change it to `--module=frogatto`.  This will make the engine run frogatto instead of citadel.

Also, look for a chunk of text that says `--update-module=true` and change it to `--update-module=false`.   You're turning-off the auto-update process for Frogatto itself, leaving it on only for the engine, because you don't want any new changes to overwrite what you're making.

### Conclusion
This should leave you with a running copy of Frogatto, any time you double-click on the Argentum Age icon.  It will be up to you to keep the frogatto data files up to date (using git), but the engine will automatically update itself.

If you're curious, there's a [similar tutorial for Argentum Age](https://github.com/davewx7/citadel/wiki/GettingStartedAsADeveloper) which might offer a helpfully different way of explaining some of the same concepts.