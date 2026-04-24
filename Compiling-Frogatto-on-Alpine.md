These instructions will install the tools you need to compile and run Frogatto on Alpine Linux (v3.17). After installing alpine, the xfce desktop was installed by running `doas setup-desktop xfce`.

## Installing Tools

Make sure `git` is installed:

	doas apk add git


Optionally, install gui for git:

	doas apk add git-gui git-gitk

## Getting the Source Code
Now we need to obtain Frogatto. Frogatto is a mod for the Anura engine, so we'll need Anura first. Anura lives at [https://github.com/anura-engine/anura](https://github.com/anura-engine/anura), and Frogatto at [https://github.com/frogatto/frogatto](https://github.com/frogatto/frogatto). Therefore, to get the source code for everything, run:

	git clone https://github.com/anura-engine/anura.git
	cd anura
	git clone https://github.com/frogatto/frogatto.git modules/frogatto4

This will take a while, the frogatto repo is quite large.

## Installing Dependencies 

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

In alpine v3.17 a standalone version of libexecinfo needs to be installed from https://github.com/ronchaine/libexecinfo. With alpine v3.22 this was no longer required.

	git clone https://github.com/ronchaine/libexecinfo
	cd libexecinfo
	doas make install

**Update for Alpine v3.23 and v5 anura code:** I also needed to install `ccache` was required to prevent exiting with a `make[2]: /usr/bin/ccache: No such file or directory` error.

Installing ccache (`doas apk add ccache`) will speed up future builds, but is not required.

## Compiling and Running

To compile Frogatto, in your `anura` folder, run

	cmake buildsystem/linux-dynamic --preset=Debug
	cmake --build buildsystem/linux-dynamic/build/Debug

To make faster, you can add `--parallel "$(getconf _NPROCESSORS_ONLN)"` to the `cmake --build` command which will use all available cores.

To run Frogatto:

`./buildsystem/linux-dynamic/build/Debug/anura` from the `anura` folder.