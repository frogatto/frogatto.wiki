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
	boost1.80-dev \
	glm-dev \
	sdl2_image-dev \
	sdl2_ttf-dev \
	glew-dev \
	libvorbis-dev \
	libogg-dev \
	cairo-dev \

A standalone version of libexecinfo needs to be installed from https://github.com/ronchaine/libexecinfo:

	git clone https://github.com/ronchaine/libexecinfo
	cd libexecinfo
	doas make install

Installing ccache (`doas apk add ccache`) will speed up future builds, but is not required.

## Compiling and Running

To compile Frogatto, in your `anura` folder, run

	make

To make faster, you can use `make -j2`, where 2 is the number of cores you have.

To run Frogatto:

	./anura