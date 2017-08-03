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

### Running the Frogatto module:
Right now, 