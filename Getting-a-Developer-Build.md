If you're interested in making levels (or any sort of content for frogatto), you'll need a running, **up to date** copy of the engine.  As we're adding new things to the game, we very frequently add content that strictly requires new engine features - things which will make the game abort if you're trying to use them on earlier versions of the engine.

In order to get this, you *could* compile the game yourself, but the easiest way to do this is to use a new feature we've built which lets an Anura-driven game automatically update its engine over the internet!

### Downloading the engine:
We've got a game we're openly posting which uses this already - a deck-building card game called Argentum Age.  (Yes, as you may infer, we don't currently have a posted build of Frogatto which can do this; we'll correct that at some point, but for the time being, we can use Argentum Age's build instead.)  Start by downloading Anura from [Prebuilt-Binaries](https://github.com/anura-engine/anura/wiki/Prebuilt-Binaries).

Run this game at least once, and let it fully start up, and then quit/exit it.   This will download two things - a brand new copy of the engine, and a brand new copy of the "module" (a game-pack; a folder with all the data/image/etc files needed) for the Argentum Age game.  You don't actually need this module to run Frogatto, but AA is a delightful game that's well worth checking out.

## Locate the install

You will want to track down where Argentum Age's main data files were installed, because you want to install Frogatto's git checkout there too. The install directories should be in this form:

* Windows — `User(your username)\AppData\Roaming\citadel\dlc`
* Mac — `~/Library/Application Support/citadel/dlc`
* Linux - `~/.citadel/dlc`

If you have trouble finding it, on Windows you can run Argentum Age and then once the updater has completed, look in task manager for the `anura` process, right-click on it and select "open file location" to track down the folder.

## Run Argentum Age directly

To test the engine, go to the `citadel\dlc\anura_windows` (or mac/linux depending on platform) directory using a command line. Then run the game with,

`anura --module=citadel`

This should start up Argentum Age (but without the update process). This is running the anura engine directly with the Argentum Age module.

You can try to run Frogatto with,

`anura --module=frogatto4`

But at this point we expect that to fail complaining it can't find Frogatto. So, let's get Frogatto.

### Getting the Frogatto module:
Go to the `modules` folder below the `citadel\dlc\anura_windows` folder and clone Frogatto from github: `git clone https://github.com/frogatto/frogatto.git frogatto4` -- Frogatto now downloads from github into this folder.

### Running the Frogatto module:

Go one folder up, back to `citadel\dlc\anura_windows` (or platform equivalent) folder and run,

`anura --module=frogatto4`

Frogatto should now start.

### Conclusion
You can now run and develop Frogatto using the command line to run the game. You can run Argentum Age using the icon in the start menu if you need to update to the latest version of the engine.

If you're curious, there's a [similar tutorial for Argentum Age](https://github.com/davewx7/citadel/wiki/GettingStartedAsADeveloper) which might offer a helpfully different way of explaining some of the same concepts.