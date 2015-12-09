These instructions will install the tools you need to compile and run Frogatto on Debian 8 (Jesse). If you encounter any issues, please join us on irc at [irc://irc.freenode.net/#frogatto](irc://irc.freenode.net/#frogatto). Debian was installed with the following tools: Debian desktop, MATE, print server, ssh server, standard system utilities. Your selections may be viewed and updated by running `tasksel`.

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

Here is my basic start for any Debian-based distro I'm going to develop on:

	apt-get install build-essential autoconf automake cmake git gitk git-gui vim vim-scripts

## Getting the Source Code

Now we need to obtain Frogatto. Frogatto is a mod for the Anura engine, so we'll need Anura first. Anura lives at https://github.com/anura-engine/anura. To get the source code for everything, run:

	git clone https://github.com/anura-engine/anura.git
	cd anura/modules
	git clone https://github.com/frogatto/frogatto.git

This will take a while, the frogatto repo is quite large.

## Installing Dependencies 

Next, since Frogatto is already has a release, we'll let apt figure out how to build it.

	apt-get build-dep frogatto

However, since that release is quite old now, we'll have to install some more dependencies. In order of the errors I got while trying to compile:

	apt-get install libsdl2-dev libcairo-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libboost-filesystem-dev

Installing ccache (`apt-get install ccache`) will speed up future builds, but is not required.

## Compiling and Running

To compile Frogatto, in your `anura` folder, run

	make

To make faster, you can use `make -j2`, where 2 is the number of cores you have.

To run Frogatto:

	./anura

To run a different module, use `./anura --module=«name of module folder»`.

## Next Steps

To open a specific level, use `./anura --level=to-nenes-house.cfg`. Level files are found in anura/modules/data/level. (`ls modules/frogatto/data/level/**` provides a nice list, if your shell supports `**` globbing.) For more information, see [[Command Line Options]]. 

Now you're set to script Frogatto! If you're new, first join our IRC channel. (We're [irc://irc.freenode.net/#frogatto](irc://irc.freenode.net/#frogatto)) The wiki [[home]] page is a good general starting point, and [[A Gentle Introduction to Frogatto Formula Language]] is a good tutorial.