Windows
=======

Build using VS.

Mac
===

Build using Xcode.

Linux
=====

**Ok so** the way development for Steam on Linux works is that you build stuff in a container, which matches a container Steam has. The recommended one is called Scout. There's also Sniper, which BfW uses, but it requires us to bug Valve for access atm. We have to use Sniper because Anura will not build in Scout.

https://gitlab.steamos.cloud/steamrt/steam-runtime-tools/-/blob/main/docs/container-runtime.md

Instructions seem to be at https://gitlab.steamos.cloud/steamrt/steam-runtime-tools/-/blob/main/docs/slr-for-game-developers.md

First, make sure you have the version of Anura you want to build checked out. You may say this is obvious, but I just forgot myself while writing this so here we are.

I then ran the following in my Programs folder to get the container to build in.

- https://gitlab.steamos.cloud/steamrt/sniper/sdk/-/blob/steamrt/sniper/doc/toolbx.md
	> sudo apt install podman-toolbox
	> toolbox create -i registry.gitlab.steamos.cloud/steamrt/sniper/sdk sniper
	> toolbox enter sniper

Then, navigating back to my Anura folder in the container, we build the game. We probably install a few extraneous deps here.

> sudo apt install ccache libsdl2-dev libcairo-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libboost-filesystem-dev libglew-dev libvorbis-dev libglm-dev libboost-atomic1.74-dev libboost-chrono1.74-dev libboost-container1.74-dev libboost-context1.74-dev libboost-contract1.74-dev libboost-coroutine1.74-dev libboost-date-time1.74-dev libboost-exception1.74-dev libboost-fiber1.74-dev libboost-filesystem1.74-dev libboost-graph1.74-dev libboost-graph-parallel1.74-dev libboost-iostreams1.74-dev libboost-locale1.74-dev libboost-log1.74-dev libboost-math1.74-dev libboost-mpi1.74-dev libboost-mpi-python1.74-dev libboost-numpy1.74-dev libboost-program-options1.74-dev libboost-python1.74-dev libboost-random1.74-dev libboost-regex1.74-dev libboost-serialization1.74-dev libboost-stacktrace1.74-dev libboost-system1.74-dev libboost-test1.74-dev libboost-thread1.74-dev libboost-timer1.74-dev libboost-type-erasure1.74-dev libboost-wave1.74-dev libboost1.74-tools-dev libmpfrc++-dev libntl-dev libboost-nowide1.74-dev
> make clean && ccache -C && CXXFLAGS=-O3 make -j$(nproc)
> strip anura

The above commands make Anura most optimizedly, and then strip the debugging symbols from it for size.


We can then test this by installing Sniper for Steam...

> steam steam://install/1628350

...and running Anura with it. (In the Anura folder.)

> LD_LIBRARY_PATH=./libs ~/.local/share/Steam/steamapps/common/SteamLinuxRuntime_sniper/run-in-sniper ./anura

Unfortunately, all this fails with

```
./anura: error while loading shared libraries: libboost_regex.so.1.74.0: cannot open shared object file: No such file or directory
```

and at this point I do not know how to proceed.