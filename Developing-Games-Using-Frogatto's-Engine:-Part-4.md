# Developing Games Using Frogatto's Engine: Part 4/5

*This tutorial is in the process of being translated from [[the 2012 version|https://frogatto.com/developing-games-using-the-frogatto-engine-table-of-contents/]] on [[frogatto.com|https://frogatto.com]]. It is not complete yet; you should not follow it.*



For part 3 of the tutorial on developing a game with the Frogatto engine, I've decided to do a series of videos demonstrating how to add walking, jumping, and crouching to Elisa. I recommend watching the videos in as high resolution as you can. While the videos are from 2012; the transcription, which is not complete yet, has been updated where needed for 2018. This is the second video in the series. If you are confused about what code is going where (some of this part of the tutorial moves really quickly) scroll to the bottom and see if you can find it in the example code there.

## Jumping:

<div align="center">
	<a href="https://www.youtube.com/watch?v=-BEbPramWYI" title="Watch on YouTube">
		<img src="https://img.youtube.com/vi/-BEbPramWYI/0.jpg" width=560 height=315 alt="Frogatto Engine Tutorial -- Building a simple platformer">
		https://www.youtube.com/watch?v=-BEbPramWYI
	</a>
</div>

The video above was produced in 2012, for an older version of this tutorial. It has been transcribed below, and a few alterations needed for the 2017 version of the engine have been noted.

## Intro

[0:00]

OK, so we have Elisa walking around and she can hit people. The next step, in this video, we want to make her jump.

So, to make her jump, we want to add her jump animation of course. To do that, I'm going to go ahead and I'll duplicate her stand animation (in the editor). We'll call it jump. (ie, `id: "jump",`) We'll click on the jump animation code and then we'll click on the jump animation in the spritesheet that pops up.

What's interesting when you're implementing jumping is you probably want to make two animations. One where we jump, and the other where we fall. The difference is that jump is used when somebody presses a jump button and they accelerate upwards, and after the jump animation finishes they go into their fall animation. [1:00] Now, if somebody just walks off a ledge or whatever, they're just going to go straight into falling.

## Adding the Animations

For Elisa, the difference between jump and fall is that fall is only going to have one frame, while jump is the whole deal of four frames. (Here, we duplicate the jump animation, name it fall, click on the last frame of the jump animation row to use it, and set `frames` to `1`.)

We can see this jump animation playing for us (when we select it again). It doesn't look particularly good right now but that's fine. Let's make it actually get used!

## A Note on Debugging

What we want to have is when somebody presses the jump button then Elisa will jump. After on_end_walk_anim, we'll add on_ctrl_jump. Now—just a recommendation—one of the most useful ways to debug frogatto is to use the `debug()` command. [2:00] We'll put `on_ctrl_jump: "debug('jumping')",`, so this will put the message 'jumping' when the jump button is pressed. If I mouse over the level in the editor, and press the jump button, we can see this event is getting intercepted and it's printing the jump button every time I press jump. So that's very useful if you're not sure if something's working or why it doesn't have the correct behaviour. And, what's nice is you can also give it any number of arguments and you can put parameters in. Say we wanted to put a y position we we would do `debug('jumping', y)` and it would actually show us the variable.

## Jump Logic

We want to make Elisa jump when we trigger on_ctrl_jump. But, for her to be able to jump, her animation should be standing. So, we'll set the event to `on_ctrl_jump: "if(animation in ['stand'], debug('jumping'))",`. I'm doing the same thing that I did before where instead of equalling I'll make it in a list so we can add more animations if there's other animations that she could jump from.

[3:00]

So, she has to be standing to be able to jump, so that already means that she'll be on solid ground. We'll replace the debug call with `set(animation, 'jump')`. When we try that, she goes into the jump. Of course, it doesn't really do anything other than change the animation which isn't exactly what we want. Also, I notice this animation has a reverse flag which we don't want, so I'll remove it. We just want the jump to go forwards, not backwards. Same with the fall animation.

Now, what we want when she jumps - ah - firstly, if she falls, when she lands she should go into her standing animation. [4:00] That is done with `on_collide_feet`, the event that's fired when the bottom of the sprite collides with the ground. So, we add `on_collide_feet: "set(animation, 'stand')"` after our on_ctrl_jump handler.

Now we have to make Elisa's jump actually give her some upwards momentum. I'm going to start by making it so when she goes into her jump it gives her, like, -2000 velocity. (In the jump animation definition, add `velocity_y: -2000` to the last line.) I have no idea if that's right.

### Using the Debug Console

To kind of kick this off, because we have Elisa in this state where she's kind of at the end of her jump animation ([5:00]) which isn't really what we want, I'm going to open the debugger by pressing ctrl-d and run `set(animation, 'stand')` by pressing enter so she goes back to standing. The debugger is useful if you get anything into a bad situation like this because normally that shouldn't happen. By editing our code we got that to happen, and we need to kind of recover and get her back to standing. We'll make the debugger go away by pressing ctrl-d again.

## Testing the Jump

Now when Elisa jumps, because we added this velocity thing, it should give her some y velocity. Let's see if that works, so, yep, she goes up and then because we have this on_collide_feet thing when she lands again she goes back to standing. So this jumping actually seems to work which is nice. And, actually, I realize a mistake I made already – I can't jump from her walking animation! [6:00] This on_ctrl_jump should be in stand or if she's in walk she should also be able to jump. (`on_ctrl_jump: "if(animation in ['stand', 'walk'], set(animation, 'jump'))",`) So yeah, this works OK, the jump actually works.

It does have a few problems, for one thing it would be nice if she could actually move. Like, if she's walking and then you jump and keep trying to move she doesn't really keep any of her momentum. Another problem is that in most platformers you like it if you can kind of tap the jump to not jump as high or press it harder to jump further. This doesn't really do that yet.

What we're going to do is firstly we're going to say that, after `on_ctrl_jump`, when we finish jumping we will set the animation to falling with `on_end_jump_anim: "set(animation, 'fall')",`. [7:00] Because this isn't something that's going to be completely obvious that it happens this is an example of where I'll use debug to say 'fall' so that we can make sure that when we jump it goes into the fall with `on_end_jump_anim: "[debug('fall'), set(animation, 'fall')]",`. So we can see that and it's interesting that it's about the peak of her jump at the moment that she changes to fall. OK. So we can remove the debug.

## Tweaking Jump Height

Now, what we can do is first let's see if the… so… I think this jump animation could play a little bit faster. (Let's change the `duration` of the jump animation to 4.)

The way that you can make your platformer have the effect where you just tap the jump and it doesn't jump very high is we make jump's `velocity_y` much much less. Let's make it -1200 (instead of -2000). [8:00] This should give us sort of a tap-jump. So that's a very small jump. Now, what we want is that when they're holding down the jump key and while we're in the jump animation, it will give her some extra velocity. So what we're going to do is, after `on_ctrl_jump`, `on_process_jump: "if(ctrl_jump, add(velocity_y, -50))",`. This means, if the jump button is pressed, we're going to add to `velocity_y` and we'll add—I don't know what a good value is, -50?—and see if that works.

We can see that that makes her jump a little higher. Let's change it to -100 and see how that works out. OK. So that's probably a little too high, but we can see that it definitely works. I get a short jump if I hold it down and a higher jump if I tap it. So let's make it like -70. [9:00] … OK, that doesn't seem too bad. -80? … I kind of like that. We can see she jumps 5 squares high which is quite high.

## Mid-Air Movement

Next, we want to make it so Elisa can actually move in mid-air. What we want to do is make it so while we're processing jump or fall… we'll put this in `on_process`… and we want to be able to turn while she's jumping too, at the moment the arrow keys are completely unresponsive and she can't turn or anything while she's actually jumping… [10:00] So we'll add `if(animation in ['jump', 'fall'], something)` to the end of `on_process`. We'll have two independent commands - I think that's going to be easiest - one for ctrl_left and one for ctrl_right. So, `something` becomes:
```
[if(ctrl_left, [set(facing, -1), add(velocity_x, -50)]),
if(ctrl_right, [set(facing, 1), add(velocity_x, 50)])
```

This will set her facing and we will sort of manually give her some x velocity. I don't know what a good value is so let's do negative 50. [11:00] The first line is the left rule, the second line is the right rule and is quite similar.

Okay. By the way, just a nice feature, if there's an error, we can mouse over the error in the bottom-right corner and it actually tells us what the error is. It tells us that on line 10 there's an unmatched bracket. We fix this error by adding a `]` to the end of the second line from above. We can see that everything is okay now.

The whole `on_process` event now looks like this:
```
on_process: "[
	if((ctrl_left or ctrl_right) and animation in ['stand'], 
		[set(animation, 'walk')]),
	if(animation in ['jump', 'fall'], [
		if(ctrl_left, [set(facing, -1), add(velocity_x, -50)]),
		if(ctrl_right, [set(facing, 1), add(velocity_x, 50)])
	]),
]",
```

So, let's try this out! … OK! I can actually make a move and turn while jumping. The effect is probably a little bit too dramatic right now. Let's turn the `50`s down to `40`s… 

[12:00]

Yeah, I think that's quite reasonable now. So, that is Elisa jumping. Jumping looks like it works completely, she can jump and use her attack. We would probably like some different graphics for her attack when she's jumping but we don't currently have those – so we're just gonna go with this for now!

[12:27]

-----

Next up: [[Developing-Games-Using-Frogatto's-Engine:-Part-5]]

-----

## Listing: elisa.cfg

The complete code listing for Elisa, after this tutorial so far:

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

on_process_walk: "if(not (ctrl_left or ctrl_right), set(animation, 'stand'),
                   set(facing, if(ctrl_left, -1, 1)))",                
on_end_walk_anim: "set(animation, 'walk')",

on_ctrl_jump: "if(animation in ['stand', 'walk'], set(animation, 'jump'))",
on_process_jump: "if(ctrl_jump, add(velocity_y, -80))",
on_end_jump_anim: "[set(animation, 'fall')]",

on_collide_feet: "set(animation, 'stand')",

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