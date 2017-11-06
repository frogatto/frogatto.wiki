# Developing Games Using Frogatto's Engine: Part 1

*This tutorial is in the process of being translated from [[the 2012 version|https://frogatto.com/developing-games-using-the-frogatto-engine-table-of-contents/] on [[frogatto.com|https://frogatto.com]]. It is not complete yet; you should not follow it.*

## So, you want to make your own game?

This is the first page of a walkthrough which will show just how to do that. This walkthrough is targeted at people with some technical knowledge — ideally, you:
* are comfortable running Frogatto from the command line
* can pass arguments to it, such as `--edit-and-continue`
* can edit plain text files
* have some general coding knowledge, such as Python or C++
I will also assume that you have some level of familiarity with the Frogatto Editor (accessible by pressing `ctrl`-`e` while in a game of Frogatto).

## Introduction

We are going to develop a simple platform game, Elisa's Quest. It will feature our sword-wielding heroine, Elisa!

Frogatto's engine is called Anura. Each game that uses Anura has its own module. We will develop Elisa's Quest as a new module, so we don't have to interfere with our copy of the Frogatto module.

To create the new module for Elisa’s Quest, we first make a new directory in our Frogatto install. In the `modules` folder, there is a folder called `frogatto`. We will create a folder beside it, called `elisa`. In that folder, we create a new file called `module.cfg` using our favourite text editor. We will add the following text to it:
```javascript
{
	id: "elisa"
}
```
The file we just made, `~/modules/elisa/module.cfg`, is our module configuration file. For now we're only setting the ID of the module, but we will add more settings here later.

## Adding Objects

In our game, we'll want Elisa to jump from platform to platform, battling vampire bats, collecting coins, and avoiding traps of spikes. Each of these things — our heroine, the platforms, bats, coins, and spikes — are examples of game _objects_ that we must define to the game engine. 

An object's appearance and behaviour is specified in a single .cfg file that will be placed under `~/modules/elisa/data/objects/`. It can be placed directly in this directory or in any sub-directory, so if you're making a substantial game, it’s a good idea to categorize the different objects into different directories.

An object also needs a sprite sheet, a .png file which contains its art. Multiple objects can share a single sprite sheet, or one complex object might have its images split across multiple sprite sheets. All our sprite sheets will go in `~modules/elisa/images/` – this is the directory Anura will search for our images.

We'll start by defining our heroine, Elisa.

Here is the sprite sheet for her, which goes in `~modules/elisa/images/characters/elisa-spritesheet1.png`.

<div align="center"><img src="https://raw.githubusercontent.com/wiki/frogatto/frogatto/images/elisa_tutorial/elisa-spritesheet1.png" width=500 height=350></div>

Both the background colour (hex `#6f6d51`) and the red rectangles (hex `#f9303d`) are special colours. The Anura engine treats as fully transparent. This allows you to organize your sprite sheets and indicate frame boundaries. This isn’t strictly necessary – Anura fully supports the alpha channel which is used for transparency as well. (I recommend using the solid colours when you can, though - they make stray pixels much more apparent.)

Note also the size of the image. In Anura, for compatibility with different graphics cards, we recommend a spritesheet's dimensions be an even number smaller than 2048. For example; `100`, `500`, `512`, and `1024` are all valid dimensions.

… to be continued.