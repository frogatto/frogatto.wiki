Anura Windows Build Instructions
================================

Update: See https://github.com/anura-engine/anura/tree/trunk/windows. Ignore below.

Assumes the following are installed 
 * git (I like to use [Git Extensions](https://gitextensions.github.io/).)
 * [mercurial](https://tortoisehg.bitbucket.io/)
 * [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/vs/features/cplusplus/)
   * Community edition is good.
   * Choose the installation options for Visual C++ and for building Windows Desktop Applications.
 * [7-zip](https://sourceforge.net/projects/sevenzip/)

Decide on a directory to put the [Anura project](https://github.com/anura-engine/anura/) and dependencies. I like to use `C:\projects`.
Open a command prompt, change directory to your projects directory.

_Note: box2d, lua, libvpx are optional, and are not built by default._

* cd /d c:\projects
* git clone https://github.com/anura-engine/anura.git   
(If you have write access to the project use this link git@github.com:anura-engine/anura.git)
* cd anura
* git submodule init
* git submodule update

Pull these SDL2 projects to the same "projects" directory as well

* hg clone https://hg.libsdl.org/SDL
* hg clone https://hg.libsdl.org/SDL_image
* hg clone https://hg.libsdl.org/SDL_mixer
* hg clone https://hg.libsdl.org/SDL_ttf

Building SDL
* Open MSVC2017 IDE
* Select File|Open Project C:\Projects\SDL\VisualC\SDL.sln
  * Re-target SDK and Toolset if prompted to do so
  * Select Release|Win32 Configuration. 
  * Hit Ctrl-Shift-B or Build|Build Solution
* Select File|Open Project C:\Projects\SDL_image\VisualC\SDL_image.sln
  * Re-target SDK and Toolset if prompted to do so
  * Select Release|Win32 Configuration. 
  * Select all the projects within the solution by holding down Ctrl while clicking them, then right-click and choose Properties
  * Add the following to VC++ Directories|Include Directories: `..\..\SDL\include;..\..\..\SDL\include;`
  * Add the following to VC++ Directories|Library Directories: `;..\..\SDL\VisualC\Win32\Release;..\..\..\SDL\VisualC\Win32\Release;`
    * Yes, it doesn't work if you don't include both. No, I don't know why.
$(VC_IncludePath);$(WindowsSDK_IncludePath);..\..\SDL\include;..\..\..\SDL\include;
  * Hit Ctrl-Shift-B or Build|Build Solution
* Select File|Open Project C:\Projects\SDL_mixer\VisualC\SDL_mixer.sln
  * Re-target SDK and Toolset if prompted to do so
  * Select Release|Win32 Configuration. 
  * Select all the projects within the solution by holding down Ctrl while clicking them, then right-click and choose Properties
  * Add the following to VC++ Directories|Include Directories: `..\..\SDL\include;..\..\..\SDL\include;`
  * Add the following to VC++ Directories|Library Directories: `;..\..\SDL\VisualC\Win32\Release;`
    * I had to specify my full path, `;C:\Users\rober\source\repos\anura-engine\SDL\VisualC\Win32\Release;`, for this to work.
  * Hit Ctrl-Shift-B or Build|Build Solution
* Select File|Open Project C:\Projects\SDL_ttf\VisualC\SDL_ttf.sln
  * Re-target SDK and Toolset if prompted to do so
  * Select Release|Win32 Configuration. 
  * Select all the projects within the solution by holding down Ctrl while clicking them, then right-click and choose Properties
  * Add the following to VC++ Directories|Include Directories: `..\..\SDL\include;..\..\..\SDL\include;`
  * Add the following to VC++ Directories|Library Directories: `;..\..\SDL\VisualC\Win32\Release;`
    * I had to specify my full path, `;C:\Users\rober\source\repos\anura-engine\SDL\VisualC\Win32\Release;`, for this to work.
  * Hit Ctrl-Shift-B or Build|Build Solution

Download zlib. http://zlib.net/zlib-1.2.11.tar.gz
* Extract into c:\projects  (obviously, the _contents_ of the tar file; you may have to extract twice)
* rename from 'zlib-1.2.11' to 'zlib'
* if the contents of zlib is just another folder named 'zlib-1.2.11', then cut everything inside that folder and paste it to the parent directory

Download Bzip2. ~~http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz~~ https://downloads.sourceforge.net/project/bzip2/bzip2-1.0.6.tar.gz
* Extract into c:\projects
* (no rename)
* if the contents of bzip2-1.0.6 is just another folder named 'bzip2-1.0.6', then cut everything inside that folder and paste it to the parent directory

Download glew. http://sourceforge.net/projects/glew/files/glew/1.9.0/glew-1.9.0-win32.zip/download
* Extract into c:\projects

Download gtk windows binaries. ~~http://win32builder.gnome.org/gtk+-bundle_3.6.4-20130921_win32.zip~~ [http://lassauge.free.fr/qemu/release/gtk+-bundle_3.6.4-20130921_win32.zip](http://lassauge.free.fr/qemu/release/gtk+-bundle_3.6.4-20130921_win32.zip)?
* Extract into c:\projects

Download boost. https://www.boost.org/users/history/version_1_71_0.html ([https://boostorg.jfrog.io/artifactory/main/release/1.71.0/source/boost_1_71_0.zip](https://boostorg.jfrog.io/artifactory/main/release/1.71.0/source/boost_1_71_0.zip))
Extract that into c:\projects and rename the directory to just 'boost'
* From Windows Start Menu, find and run "Developer Command Prompt for VS 2017"
* cd C:\Projects\boost\boost_1_71_0
* set ZLIB_SOURCE="c:\projects\zlib"
* set BZIP2_SOURCE="C:\Projects\bzip2-1.0.6"
* bootstrap
* b2 toolset=msvc variant=debug   link=static threading=multi architecture=x86 runtime-link=shared --without-mpi --stagedir=stage32-debug-static   stage
* b2 toolset=msvc variant=release link=static threading=multi architecture=x86 runtime-link=shared --without-mpi --stagedir=stage32-release-static stage
* (then wait)

Download Box2D 2.2.1: https://code.google.com/p/box2d/downloads/detail?name=Box2D_v2.2.1.zip&can=2&q= ([https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/box2d/Box2D_v2.2.1.zip](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/box2d/Box2D_v2.2.1.zip))
* Extract into c:\projects
Build Box2D
* From MSVC, File|Open Project C:\Projects\Box2D_v2.2.1\Build\vs2010\Box2D.sln
* Select Release|Win32 for the build configuration
* Hit F7 or Build|Build Solution

If you want libvpx support (default in the build file) you need to build libvpx
* cd /d c:\projects
* git clone https://chromium.googlesource.com/webm/libvpx
Then follow the follwing instructions for building http://www.webmproject.org/code/build-prerequisites/
(Requires cygwin or msys to be installed)
Alternatively you can change the project pre-processor options to remove USE_LIBVPX

Download lua. http://www.lua.org/ftp/lua-5.2.2.tar.gz
* ~~Extract into c:\projects~~
* ~~rename the 'lua-5.2.2' folder to 'lua'~~
* grab the prebuilt libs for 5.2.3 from https://sourceforge.net/projects/luabinaries/files/5.2.3/Windows%20Libraries/Static/ and put it in ~\vs2013\lua\Release\Win32\* I think, but the error will tell you where it goes if you mess it up.

Update the contents of Projects\anura\external
* Replace the existing library, header, and dll files with the new versions acquired above
```powershell
cd C:\Projects\
erase anura\external\lib\Win32\libboost*
copy boost\boost_1_67_0\stage32-debug-static\lib\*-x32-*.lib anura\external\lib\Win32

REM *** This part you may want to do by hand with file explorer, because it is a ton of files 
REM *** and the command written here seems not to work... FIXME
erase anura\external\include\boost
copy  boost\boost_1_67_0\boost anura\external\include\

copy /Y SDL\VisualC\Win32\Release\*.lib anura\external\lib\Win32
copy /Y SDL\VisualC\Win32\Release\*.exp anura\external\lib\Win32
copy /Y SDL\VisualC\Win32\Release\*.dll anura\external\bin\Win32
copy /Y SDL_ttf\VisualC\Win32\Release\*.lib anura\external\lib\Win32
copy /Y SDL_ttf\VisualC\Win32\Release\*.exp anura\external\lib\Win32
copy /Y SDL_ttf\VisualC\Win32\Release\*.dll anura\external\bin\Win32
copy /Y SDL_image\VisualC\Win32\Release\*.lib anura\external\lib\Win32
copy /Y SDL_image\VisualC\Win32\Release\*.exp anura\external\lib\Win32
copy /Y SDL_image\VisualC\Win32\Release\*.dll anura\external\bin\Win32
copy /Y SDL_mixer\VisualC\Win32\Release\*.lib anura\external\lib\Win32
copy /Y SDL_mixer\VisualC\Win32\Release\*.exp anura\external\lib\Win32
copy /Y SDL_mixer\VisualC\Win32\Release\*.dll anura\external\bin\Win32
erase anura\external\include\SDL\*
copy  SDL\include\* anura\external\include\SDL\
copy  SDL_ttf\*.h anura\external\include\SDL\
copy  SDL_image\*.h anura\external\include\SDL\
copy  SDL_mixer\*.h anura\external\include\SDL\
```
**OR** in WSL
```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

export ANURA_DIR=anura
export BOOST_DIR=boost_1_71_0
export BOX2D_DIR=Box2D_v2.2.1
rm -r $ANURA_DIR/external/lib/Win32/libboost* || true
cp $BOOST_DIR/stage32-release-static/lib/*-x32-*.lib $ANURA_DIR/external/lib/Win32/

rm $ANURA_DIR/external/include/boost -r
rm $ANURA_DIR/vs2013/boost/lib -r
cp -r $BOOST_DIR/boost $ANURA_DIR/external/include/
cp -r $BOOST_DIR/stage32-*/lib $ANURA_DIR/vs2013/boost/

cp SDL/VisualC/Win32/Release/*.lib $ANURA_DIR/external/lib/Win32
cp SDL/VisualC/Win32/Release/*.exp $ANURA_DIR/external/lib/Win32
cp SDL/VisualC/Win32/Release/*.dll $ANURA_DIR/external/bin/Win32
cp SDL_ttf/VisualC/Win32/Release/*.lib $ANURA_DIR/external/lib/Win32
cp SDL_ttf/VisualC/Win32/Release/*.exp $ANURA_DIR/external/lib/Win32
cp SDL_ttf/VisualC/Win32/Release/*.dll $ANURA_DIR/external/bin/Win32
cp SDL_image/VisualC/Win32/Release/*.lib $ANURA_DIR/external/lib/Win32
cp SDL_image/VisualC/Win32/Release/*.exp $ANURA_DIR/external/lib/Win32
cp SDL_image/VisualC/Win32/Release/*.dll $ANURA_DIR/external/bin/Win32
cp SDL_mixer/VisualC/Win32/Release/*.lib $ANURA_DIR/external/lib/Win32
cp SDL_mixer/VisualC/Win32/Release/*.exp $ANURA_DIR/external/lib/Win32
cp SDL_mixer/VisualC/Win32/Release/*.dll $ANURA_DIR/external/bin/Win32
rm -r $ANURA_DIR/external/include/SDL/*
cp -r  SDL/include/* $ANURA_DIR/external/include/SDL/
cp -r  SDL_ttf/*.h $ANURA_DIR/external/include/SDL/
cp -r  SDL_image/*.h $ANURA_DIR/external/include/SDL/
cp -r  SDL_mixer/include/*.h $ANURA_DIR/external/include/SDL/

rm -r $ANURA_DIR/vs2013/Box2D/Release/Win32/* || true
cp -r $BOX2D_DIR/Build/vs2010/bin/Release/* $ANURA_DIR/vs2013/Box2D/Release/Win32/
```

Finally load the the anura project into the MSVC IDE: File|Open Project C:\Projects\anura\vs2012\anura\anura.sln
* Select Release|Win32 for the build configuration
* Select the anura project within the solution, then right-click and choose Properties
  * Add the following to VC++ Directories|Library Directories: `;..\boost\lib;`
  * Add the following to VC++ Directories|Include Directories: `;..\..\..\SDL_mixer\include;..\..\..\SDL_ttf;..\..\..\SDL_image`
  * Set the following as Debugging|Working Directory: $(ProjectDir)../../build-Win32
* Hit F7 or Build|Build Solution

You can clean the solution with the following script. (Run it in your build root, in my case, ~Anura/build-Win32, in WSL.)
```bash
rm -r modules/Cube_Trains
rm -r modules/elisa
rm -r modules/lib_dialog
rm -r modules/tbs
rm -r modules/frogatto/\.git
rm -r modules/citadel
```

Note: Some amount of debugging is available with MS Visual Studio via the command `msbuild /pp:pp.log`. Run in "Developer Command Prompt" in Visual Studio.