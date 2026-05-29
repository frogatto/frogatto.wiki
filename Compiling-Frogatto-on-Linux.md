These instructions will install the tools you need to compile and run Frogatto on Linux. The names of the libraries can vary from one distribution to the next, however, the steps remain largely similar.

## Installing Tools

Here, we will install the required tools in order to download and compile

### Debian

These instructions will install the tools you need to compile and run Frogatto on Debian 8 (Jesse).  Debian was installed with the following tools: Debian desktop, MATE, print server, ssh server, standard system utilities. Your selections may be viewed and updated by running `tasksel`.

The first task is to enable non-free software on Debian. To view current software sources, run `cat /etc/apt/sources.list`. The sources.list should have contrib and non-free enabled like this:

	deb http://httpredir.debian.org/debian/ jessie main contrib non-free
	deb-src http://httpredir.debian.org/debian/ jessie main contrib non-free
	 
	deb http://security.debian.org/ jessie/updates main contrib non-free
	deb-src http://security.debian.org/ jessie/updates main contrib non-free
	 
	deb http://httpredir.debian.org/debian/ jessie-updates main contrib non-free
	deb-src http://httpredir.debian.org/debian/ jessie-updates main contrib non-free
	 
	deb http://httpredir.debian.org/debian/ jessie-backports main contrib non-free
	deb-src http://httpredir.debian.org/debian/ jessie-backports main contrib non-free

Now, let's install some common development tools. (This is a good start for any Debian-based distro.)

	apt-get install build-essential autoconf automake cmake git gitk git-gui vim vim-scripts


### Alpine Linux
These instructions will install the tools you need to compile and run Frogatto on Alpine Linux (v3.17). After installing alpine, the xfce desktop was installed by running `doas setup-desktop xfce`.

	doas apk add git


Optionally, install gui for git:

	doas apk add git-gui git-gitk


## Getting the Source Code

Now we need to obtain Frogatto. Frogatto is a mod for the Anura engine, so we'll need Anura first. Anura lives at [https://github.com/anura-engine/anura](https://github.com/anura-engine/anura), and Frogatto at [https://github.com/frogatto/frogatto](https://github.com/frogatto/frogatto). Therefore, to get the source code for everything, run:

	git clone https://github.com/anura-engine/anura.git
	cd anura/modules
	git clone https://github.com/frogatto/frogatto.git

This will take a while, the frogatto repo is quite large.

## Installing Dependencies

### Debian

Next, since Frogatto is already has a release, we'll let apt figure out how to build it.

	apt-get build-dep frogatto

However, since that release is quite old now, we'll have to install some more dependencies:

	apt-get install libsdl2-dev libcairo-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libboost-filesystem-dev libglew-dev libvorbis-dev libglm-dev

Installing ccache (`apt-get install ccache`) will speed up future builds, but is not required.

### Alpine Linux

	doas apk add build-base \
	sdl2-dev \
	freetype-dev \
	boost-dev \
	glm-dev \
	sdl2_image-dev \
	sdl2_mixer-dev \
	sdl2_ttf-dev \
	glew-dev \
	libvorbis-dev \
	libogg-dev \
	cairo-dev \
	cmake

In Alpine v3.17 a standalone version of libexecinfo needs to be installed from https://github.com/ronchaine/libexecinfo. With Alpine v3.22 this was no longer required.

	git clone https://github.com/ronchaine/libexecinfo
	cd libexecinfo
	doas make install

**Update for Alpine v3.23 and v5 anura code:** I also needed to install `ccache` was required to prevent exiting with a `make[2]: /usr/bin/ccache: No such file or directory` error.

Installing ccache (`doas apk add ccache`) will speed up future builds, but is not required.


## Compiling and Running

### Debian?

To compile Frogatto, in your `anura` folder, run

	make

To make faster, you can use `make -j2`, where 2 is the number of cores you have.

To run Frogatto:

	./anura

### Alpine Linux

To compile Frogatto, in your `anura` folder, run

	cmake buildsystem/linux-dynamic --preset=Debug
	cmake --build buildsystem/linux-dynamic/build/Debug

To make faster, you can add `--parallel "$(getconf _NPROCESSORS_ONLN)"` to the `cmake --build` command which will use all available processors.

To run Frogatto:

`./buildsystem/linux-dynamic/build/Debug/anura` from the `anura` folder.

## Build system history

### ????-??-??: Makefile (run `make` to build)

### 2023-06-04: vcpkg

vcpkg was used for dependency resolution to work around [issue 586](https://github.com/frogatto/frogatto/issues/586), "text corruption on Linux". I don't quite have a good handle on what system packages are needed now, but generally the install process should go something like this (for Debian):

Somewhere convenient, [install vcpkg](https://vcpkg.io/en/getting-started.html). In a nutshell:
```bash
sudo apt install git autoconf autoconf-archive bison gperf
sudo apt install build-essential libx11-dev libxft-dev libxext-dev
git clone https://github.com/Microsoft/vcpkg.git
vcpkg/bootstrap.sh
```
Add the vcpkg binary to you PATH or use an absolute path or something. Then in the Anura base directory, run:
```
vpckg install
make -j`nproc`
./anura
```

### 2026/05/29: cmake

See current section of 'Compiling and Running'