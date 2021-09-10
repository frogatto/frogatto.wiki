# Frogatto Release Process

- Bump version number on Frogatto main screen.
	- Set in ~/modules/frogatto/module.cfg.
	- last was 0.20

- Upload depots to Steam
	- Upload: https://partner.steamgames.com/apps/depotuploads/865030
		- Do NOT select a branch live build. Leave it at None! It is buggy.
		- Common assets file, `frogatto.zip` (on Windows)
			- Generate the Windows assets file, then, before cleaning the solution:
				-  Copy the ~/build-Win32/modules folder to a scratch location.
			- Zip up the modules folder, such that the zip file has a top-level folder called `modules`.
			- NOTE: You must have the Frogatto module folder be called `frogatto4`. `frogatto` is the previous version of the game and will not work.
		- Windows assets file, `anura-win.zip`
			- Visual Studio
				- Build Anura "Relase|Win-32"
				- Copy the frogatto4 folder out of `~anura\build-win32\modules`, this will be our common assets files for the firsnt step.
				- Files and modules can be included/excluded in `~anura\vs2013\anura\excluded_from_build_files.txt`.
			- Zip up the build-Win32 folder, such that - again - there is a top-level folder called `modules`.
		- Linux assets file, `anura-linux.zip`
			- In the folder with the Anura root directory in it, such that ./Anura/modules is the modules folder, run the following script:
				```bash
				which setopt > /dev/null && setopt +o nomatch
				which setopt > /dev/null && setopt localoptions rmstarsilent
				echo Working...
				rm -rf anura-linux
				cp -r Anura anura-linux
				cd anura-linux
				strip anura
				rm -rf .git/ modules/* build* utils src android MacOS vs2013 external imgui
				zip -r anura-linux.zip .
				mv anura-linux.zip ../
				cd ../
				rm -rf anura-linux
				echo -ne "\a"
				```
			- Note that this script does not produced a cleaned modules folder, this is produced during the Windows build process instead.
	- Wait for the "building depot" step to finish, usually about 1 minute.
		- Commit with note, but DO NOT set as live build. 
		
	- Use the depots: https://partner.steamgames.com/apps/builds/865030
		- Select default, preview changes for newly uploaded depot.
		- Enter the same comment as before, and "set build live now".
		- Restart steam to flush changes & check for updates.