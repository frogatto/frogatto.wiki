These instructions will install the tools you need to compile and run Frogatto on Debian 8 (Jesse).  Debian was installed with the following tools: Debian desktop, MATE, print server, ssh server, standard system utilities. Your selections may be viewed and updated by running `tasksel`.

## Update for 2023-06-04

These instructions are still somewhat good, but we've switched to vcpkg for dep resolution to work around [issue 586](https://github.com/frogatto/frogatto/issues/586), "text corruption on Linux". I don't quite have a good handle on what system packages are needed now, but generally the install process should go something like this:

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

When you find where this is incorrect, please update this wiki page to show the right way.

## Installing Tools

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

## Getting the Source Code

Now we need to obtain Frogatto. Frogatto is a mod for the Anura engine, so we'll need Anura first. Anura lives at [https://github.com/anura-engine/anura](https://github.com/anura-engine/anura), and Frogatto at [https://github.com/frogatto/frogatto](https://github.com/frogatto/frogatto). Therefore, to get the source code for everything, run:

	git clone https://github.com/anura-engine/anura.git
	cd anura/modules
	git clone https://github.com/frogatto/frogatto.git

This will take a while, the frogatto repo is quite large.

## Installing Dependencies 

Next, since Frogatto is already has a release, we'll let apt figure out how to build it.

	apt-get build-dep frogatto

However, since that release is quite old now, we'll have to install some more dependencies:

	apt-get install libsdl2-dev libcairo-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libboost-filesystem-dev libglew-dev libvorbis-dev libglm-dev

Installing ccache (`apt-get install ccache`) will speed up future builds, but is not required.

## Compiling and Running

To compile Frogatto, in your `anura` folder, run

	make

To make faster, you can use `make -j2`, where 2 is the number of cores you have.

To run Frogatto:

	./anura