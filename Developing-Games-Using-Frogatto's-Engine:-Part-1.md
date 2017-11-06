# Developing Games Using Frogatto's Engine: Part 1

*This tutorial is in the process of being translated from [[the 2012 version|https://frogatto.com/developing-games-using-the-frogatto-engine-table-of-contents/] on [[frogatto.com|https://frogatto.com]]. It is not complete yet; you should not follow it.*

## So, you want to make your own game?

This is the first page of a walkthrough which will show just how to do that. This walkthrough is targeted at people with some technical knowledge — ideally, you:
	- are comfortable running Frogatto from the command line
	- can pass arguments to it, such as `--edit-and-continue`
	- can edit plain text files
	- have some general coding knowledge, such as Python or C++
I will also assume that you have some level of familiarity with the Frogatto Editor (accessible by pressing `ctrl`-`e` while in a game of Frogatto).

## Introduction

We are going to develop a simple platform game, Elisa's Quest. It will feature our sword-wielding heroine, Elisa!

Frogatto's engine is called Anura. Each game that uses Anura has its own module. We will develop Elisa's Quest as a new module, so we don't have to interfere with our copy of the Frogatto module.

To create the new module for Elisa’s Quest, we will first make a new directory in our Frogatto install. In the `modules` folder, there is a folder called `frogatto`. We will create a folder beside it, called `elisa`. In that folder, we will create a new file called `module.cfg` using our favourite text editor. We will enter in this file:
```javascript
{
	id: "elisa"
}
```
This file, `~/modules/elisa/module.cfg`, is the module configuration file. For now we're only setting the ID of the module, but we will add more settings here later.

## Adding Objects

In our game, we'll want Elisa to jump from platform to platform, battling vampire bats, collecting coins, and avoiding traps of spikes. Each of these things — our heroine, the platforms, bats, coins, and spikes — are examples of game _objects_ that we must define to the game engine. 

An object's appearance and behaviour is specified in a single .cfg file that will be placed under `~/modules/elisa/data/objects/`. It can be placed directly in this directory or in any sub-directory, so if you're making a substantial game, it’s a good idea to categorize the different objects into different directories.

An object also needs a sprite sheet, a .png file which contains its art. Multiple objects can share a single sprite sheet, or one complex object might have its images split across multiple sprite sheets. All our sprite sheets will go in `~modules/elisa/images/` — this is the directory Anura will search for our images.

We'll start by defining our heroine, Elisa.

Here is the sprite sheet for her, which goes in `~modules/elisa/images/characters/elisa-spritesheet1.png`.

<img src="https://raw.githubusercontent.com/wiki/frogatto/frogatto/images/elisa_tutorial/elisa-spritesheet1.png" width=472>

Note that both the background colour (hex `#6f6d51`) and the red rectangles around the sprites (hex `#f9303d`) are special colours which the engine treats as fully transparent. This allows you to organize your sprite sheets and indicate frame boundaries. This isn’t strictly necessary – the Frogatto engine also supports the alpha channel which you can use for transparency as well. (We've found the solid colours help us notice stray miscoloured pixels.)

Note also the size of the image. In Anura, a spritesheet's dimensions must be even numbers smaller than 2048. The exact restrictions are dependant on the graphics card running the game, however. Your card may be able to handle much more than your player's cards.

… to be continued.