# Developing Games Using Frogatto's Engine: Part 5

*This tutorial is in the process of being translated from [[the 2012 version|https://frogatto.com/developing-games-using-the-frogatto-engine-table-of-contents/]] on [[frogatto.com|https://frogatto.com]]. It is not complete yet; you should not follow it.*



For part 3 of the tutorial on developing a game with the Frogatto engine, I've decided to do a series of videos demonstrating how to add walking, jumping, and crouching to Elisa. I recommend watching the videos in as high resolution as you can. While the videos are from 2012; the transcription, which is not complete yet, has been updated where needed for 2018.

## Crouching:

<div align="center">
	<a href="https://www.youtube.com/watch?v=-BEbPramWYI" title="Watch on YouTube">
		<img src="https://img.youtube.com/vi/-BEbPramWYI/0.jpg" width=560 height=315 alt="Frogatto Engine Tutorial (continued -- part 2)">
		https://www.youtube.com/watch?v=-BEbPramWYI
	</a>
</div>

The video above was produced in 2012, for an older version of this tutorial. It has been transcribed below, and a few alterations needed for the 2017 version of the engine have been noted.

## Intro

[0:00]

So, again, let's copy her standing animation. We'll change the ID to 'crouch', and set the animation frames to top row columns 3 and 4.

The crouching behaviour has some complexities, in that as long as the down arrow is held we want her to continue crouching, and when the up arrow is held we want to play her animation in reverse which is, uh, this is kind of a little bit complex! At the moment, we have it as a reversed animation - we have it going from frame 1 to frame 2, and then back to frame 1. We want it to stick to the middle of the animation as long as we are holding the down arrow. So, let's talk about how to do that!

So, what we'll do is make the down arrow make her crouch first.

Below on_process, add:
```
on_ctrl_down: "if(animation in ['stand', 'walk'], set(animation, 'crouch'))",
```

So, she can crouch if she's in her walking animation or her stand animation. So, let's try that… that played well. So, let's give her an `on_end_crouch_anim` and then she'll stand. Below `on_ctrl_down`, add:
```
on_end_crouch_anim: "set(animation, 'stand')",
```

If we press down, she'll crouch, but then she'll immediately stand up again. We actually want to pause it in her crouch. There's this special variable called `time_in_animation`, which is basically how long you've been in the animaiton.

After `on_end_crouch_anim`, add:
```
on_process_crouch: "debug(time_in_animation)",
```

This will output that variable on crouch, so when we crouch we can see that she goes through and it goes from 0 to 19. That's based on our duration (5) and the number of frames (2) and if it goes in reverse (true).

What we're going to do is make it so that we hold up this `time_in_animation` if we keep on holding the down button. We want her to stay crouching. So what we're going to do is say, "if the `time_in_animation` is equal to 10 and we're holding the down button, then we want to reduce the time in animation by 1. Modifying `on_process_crouch`, we get:
```
on_process_crouch: "if(time_in_animation = 10 and ctrl_down,
                       add(time_in_animation, -1))",
```

This condition will keep on hitting and triggering over and over until we let go of the down button, and that will allow her to proceed through the animation. So, we're kind of holding up the animation in the middle here. Let's try that… when I tap down she crouches briefly and if I hold down when I let go she stands up again. So there, we can see that crouching works perfectly now.

Now, there's one other thing of course -- crouching is going to be used to duck under things. At the moment, what we can do is go and look at what her solidity looks like. In her animation preview, the white rectangle is the solid area of the frames. Her standing solid area is about right - this is how solid she is - but if we go to her crouching frames we can see that this solid area should be reduced. The solid area is in the crouching animation definition, so we'll reduce the x value to 16 and increase the y to 24.
```
solid_area: [16,24,32,50],
```

That'll make a big difference, it means when she's crouching she really avoids being hit easily.

Now, what we can do is hit h (in the level editor) and it shows the solidity area of the character. The white is the solidity of the level, and the black is the solidity of the character. Now when she's crouching, we can see she's lower and won't get hit as easily.

Now, this does give us problems in some cases. Say she was crouching and then she stood up, but there was some moving platform that came in and was above her. This would cause a problem with the game. (Two solid things can't overlap.) There's a special event called `on_change_animation_failure` where if the animation tries to change – say it charges from crouching and now she stands, but she can't stand because now there's something above her – that's called a change animation failure. She tried to change the animation, but there's something blocking so you can't. In such a case, what we need to do is we need to handle it here. Otherwise, this would be a fatal game error because the game tries very hard to make sure that solid objects are not on top of each other. There is a special command you can use to try to re-place the object in the level, so it'll shift it as necessary, but what we're gonna do here is we'll just say that if she can't stand up we'll just set her animation to her previous animation. After `on_collide_feet`, add:
```
on_change_animation_failure: "set(animation, arg.previous_animation)",
```

This means if she's crouching and she tries to stand and she can't, it'll just keep her crouching until she is able to stand up. I think this is a good solution in a large portion of cases, but the game lets you handle this because there's different ways you might want to handle it. You might want to just make the character die in some cases if they can't change animation. However, what you want to note is that change animation failures can only happen if two animations have different solid areas. For that reason, it's good to make sure that solid areas are always the same size in different animations unless there's a really good reason why they shouldn't be. So, our crouch has a really good reason why it should be small, but everything else is the same size and that minimizes this kind of error.

Now, when we jump, we can see she kind of flies a little bit up in the air. (Relative to her hitbox.) That's because this solid area (in the jump animation) isn't quite right. When you change animation, the game changes the position of the character according to the solid position. It's really good if you can make your solid position as accurate as possible. So, let's fix that up by dragging the solid position on top of jumping elisa. And then our walking also doesn't look right, we should move our walking a little to the right. Same with attack. So, let's just make sure this all looks good!

So, that's it for now, in the next video I'll probably try to add some enemies and show you how to make Elisa interact with them.


-----

The tutorial ends here, however, no further videos were published. The code for this tutorial is available on Github at [[https://github.com/frogatto/elisa]]. Thank you for reading!

-----

## Listing: elisa.cfg

The final code listing for Elisa.

```
{
id: "elisa",
prototype: ["player_controlled"],
friction: 2000,
editor_info: { category: "elisa" },
on_end_stand_anim: "set(animation, 'stand')",
on_end_attack_anim: "set(animation, 'stand')",
on_ctrl_tongue: "[set(animation, 'attack')]",

on_process: "[if((ctrl_left or ctrl_right) and animation in ['stand'],
                [set(animation, 'walk')]),
                if(animation in ['jump', 'fall'],
                [if(ctrl_left, [set(facing, -1), add(velocity_x, -40)]),
                 if(ctrl_right, [set(facing, 1), add(velocity_x, 40)])]
                )
                ]",

on_ctrl_down: "if(animation in ['stand', 'walk'], set(animation, 'crouch'))",
on_end_crouch_anim: "set(animation, 'stand')",

on_process_crouch: "if(time_in_animation = 10 and ctrl_down,
                       add(time_in_animation, -1))",

on_process_walk: "if(not (ctrl_left or ctrl_right), set(animation, 'stand'),
                   set(facing, if(ctrl_left, -1, 1)))",                
on_end_walk_anim: "set(animation, 'walk')",

on_ctrl_jump: "if(animation in ['stand', 'walk'], set(animation, 'jump'))",
on_process_jump: "if(ctrl_jump, add(velocity_y, -80))",
on_end_jump_anim: "[set(animation, 'fall')]",

on_collide_feet: "set(animation, 'stand')",

on_change_animation_failure: "set(animation, arg.previous_animation)",

animation: [
	{
		id: "stand",
		image: "characters/elisa-spritesheet1.png",
		rect: [4,4,57,57],
		solid_area: [16,10,32,50],
		pad: 3,
		duration: 5,
		frames: 3,
		reverse: true,
		accel_x: 0,
		accel_y: 80
	},
	{
		frames_per_row: 2,

		id: "crouch",
		image: "characters/elisa-spritesheet1.png",
		rect: [181,4,234,57],
		solid_area: [16,24,32,50],
		pad: 3,
		duration: 5,
		frames: 2,
		reverse: true,
		accel_x: 0,
		accel_y: 80
	},
	{
		frames_per_row: 4,

		id: "jump",
		image: "characters/elisa-spritesheet1.png",
		rect: [9,62,62,115],
		solid_area: [19,4,35,44],
		pad: 3,
		duration: 4,
		frames: 4,
		accel_x: 0,
		accel_y: 80,
		velocity_y: -1200
	},
	{
		frames_per_row: 4,

		id: "fall",
		image: "characters/elisa-spritesheet1.png",
		rect: [180,62,233,115],
		solid_area: [18,4,34,44],
		pad: 3,
		duration: 5,
		frames: 1,
		accel_x: 0,
		accel_y: 80
	},
	
	{
		frames_per_row: 8,

		id: "walk",
		image: "characters/elisa-spritesheet1.png",
		rect: [5,121,58,174],
		solid_area: [22,10,38,50],
		pad: 3,
		duration: 6,
		frames: 8,
		accel_x: 1200,
		accel_y: 80
	},
	{
		id: "attack",
		image: "characters/elisa-spritesheet1.png",
		rect: [5,180,93,240],
		solid_area: [31,17,47,57],
		pad: 3,
		duration: 5,
		frames: 6,
		frames_per_row: 3,
		accel_y: 80
	},
	]
}
```