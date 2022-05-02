* Bump version number on Frogatto main screen.
	- Set in `~/modules/frogatto/module.cfg`.

* Prepare depots for Steam

	Depots basically work by plopping all contents on the filesystem in the *same* location.  That is to say; a user's steam games reside in `SteamApps/common/*`, and `Frogatto & Friends` would be a folder inside that.  When a user downloads the game, Steam will basically download *all* depots that match either their machine/os, or DLC ownership criterion — and it works by REPLACING; i.e. by folder-merging everything together.
	
	That's a key conceptual bit for the file path stuff, here, because it means everything's going to get dumped into the same folder, rather than all of these working by being a "series" of folders placed next to each other (i.e. the executable, and then the data in a separate folder, etc).  This is likely because so many game executables have a hard-coded assumption that their resources are in the exact same folder as the exe, so it gives developers the convenience of not having to re-code that when they deploy it on steam.  (It also makes it relatively easy for DLC to 'override' some core settings file listing what's enabled.)


	##### Depot organization:
	Our depots are split into 2 groups.  One of them is the `frogatto content` depot, which should exclusively house only what's in the `./modules/` folder, but should include ALL modules that are relevant for us to package.  This should include i.e. utility modules like `lib_2d` or `icons`, etc.
	
	The second set of modules is a set of 3 separate modules that are intended to be "what's in the anura folder", which is to say the executable itself, and all adjacent support files in that folder (essentially, everything).  This particularly needs to include the dynamically linked libraries the app uses, but it also needs to include some petty resource files like the data and images folders.  These are divvied up by platform, and ideally we want to exclude any files irrelevant to the platform at hand, because if they creep into one of the other depots (i.e. some linux libraries creep into the mac depot), then these potentially out-of-date libraries could overwrite the ones from a different OSes depot, causing "mysterious breakage".


	##### "Vanilla Copy"
	For the terms of this document, a "vanilla copy" of anura + frogatto is a copy where we've downloaded the files, unmodified from git, and plopped the `frogatto` module inside the `/modules` folder of Anura, as usual.


	- Preparing the `frogatto content`, aka common assets file.  Our goal is to make a `frogatto.zip` file.
		- Get a vanilla copy of anura+frogatto.
		- Delete everything except `[frogatto, gui, icons, lib_2d]`, in the copied modules folder.  (`gui` and `icons` may not actually be necessary, but we'll have to triage that later.  They're tiny, so it's pretty harmless.)
		- Delete the Frogatto .git folder if necessary.
		- Rename `frogatto` module to `frogatto4`, so anura can find it (windows is unable to zip up the symlink/alias/junction).
		- Zip up the modules folder, such that the zip file has a top-level folder called `modules`.
			
	
	- Preparing the mac depot:
		- build a vanilla copy of anura+frogatto, using XCode.
		- upon launching the game, an instance of Frogatto will launch, and be present in your Dock.  Right click on this, and "Show in Finder", and you'll be shown a folder with a built copy of the game.
		
		- prepare a new, empty directory for the mac depot.  We'll call this `frogatto-mac-depot`.
		- from the Frogatto instance, copy in the `Contents` folder, but omit the `Resources` folder inside of it.  This particularly should leave you with the following in your `frogatto-mac-depot` folder:
			```
				/Contents/Frameworks
				/Contents/Info.plist
				/Contents/MacOS
				/Contents/PkgInfo
			```
		- from the Frogatto instance, copy everything from inside the Resources folder, into `frogatto-mac-depot`.  **Omit the `/modules` folder.**   Something very much like the following list should now be in `frogatto-mac-depot`, in addition to what was added in the previous step:
			```
				data
				en.lproj
				es.lproj
				FILEFORMAT
				fr.lproj
				geometry.inl
				icon.icns
				images
				imgui_user.inl
				imgui.ini
				it.lproj
				master-config.cfg
				music
				pt-BR.lproj
				SConscript
				SDLMain.nib
				zh-Hans.lproj
			```
		- from your vanilla copy of anura, copy over the `anura-mac-run.sh` file from the root folder of the repo, into the root of `frogatto-mac-depot`.
		
		- **Do not** zip up the enclosing folder of `frogatto-mac-depot`.  Rather, zip up the actual interior contents of it - we do not want the contents of the zip file to extract inside of a self-enclosed folder, but we want them to all extract as a non-enclosed collection of files.
		
			
	
	- Windows assets file, `anura-win.zip`
		- Visual Studio
			- Build Anura "Relase|Win-64"
			- Clean the solution with the following script. (Run it in your build root, in my case, ~Anura/build-Win32.)
				```bash
					rm -rf .git/
					rm -rf modules/frogatto/.git/
					rm -rf modules/frogatto4/.git/
					rm -rf modules/Cube_Trains
					rm -rf modules/elisa
					rm -rf modules/lib_dialog
					rm -rf modules/tbs
					rm -rf modules/citadel
					rm -rf modules/elisa_ref
					rm -rf MacOS
					rm -rf vs2013
					rm -rf build
					rm -rf android
					rm -rf imgui
					rm -rf external
					rm -rf src
					rm -rf utils
					rm -rf windows
					rm Makefile*
					rm modules/frogatto4
					mv modules/frogatto modules/frogatto4
				```
		- Zip up the build-Win32 folder, such that - again - there is a top-level folder called `modules`.
	- Linux assets file, `anura-linux.zip`:
		```
		> rsync -a --delete Anura/ anura-linux/
		> cd anura-linux
		- Run the above "clean" script, less the last line.
		- Also `rm -r build* modules/frogatto*`.
		> mkdir sos
		> for so in $(ldd anura | sed -rn "s/^.*?=>(.*?) \(.*?$/\1/p"); cp $so sos/
		> Compress as .zip, such that the modules folder is in the root-level of the zip file.
		```
			
- Upload:
	The shortcut to the site is the following url.  Note that this is safe to be seen, publicly, because the only unique info here is just the steam id of our game, which is publicly available (i.e. any customer can literally see it on the game's store page). 
	https://partner.steamgames.com/apps/depotuploads/865030

	- Upload the build to whichever of the four depots it's appropriate for (content, mac, win linux)

	- After clicking the upload button, wait for the "building depot" step to finish, which usually lasts about 1 minute.
	
	- Commit this change with a note (i.e. a commit message), but **do not** "Set build live for branch". (Leave it at None. It is buggy.)   Do go ahead and copy this "commit message", since you'll likely want to use the exact same message for the release step which follows subsequently.
	
		
- Publish the depots to an actual branch of the live game.
	The shortcut to this page is the following url:
	https://partner.steamgames.com/apps/builds/865030
	 
	This page will list a series of "branches" of the game.  We currently only have a "default" branch.
	 
	Further down the page, you'll see a very large table, with a series of "builds" which were created in the prior "upload" step.  The build that was just created a few minutes ago, should be at the very top of this list.  At the far right of this table, there should be a table column that has, in each cell, a dropdown menu listing the available branches, and a button that says "Preview Change."
	 
	- Select the `Default` branch, and then hit `Preview Change`, on the most recent build (the one you just uploaded).
	
	- Enter the same comment as before, and click the "Set Build Live Now" button.

	
- Restart steam to flush changes & check for updates.

Notes to Integrate:
Since we switched from just having modules/frogatto as a separate depot or whatever, we now just have a folder called "modules" which needs frogatto4, gui, icons, and lib_2d in it, instead of just frogatto4.