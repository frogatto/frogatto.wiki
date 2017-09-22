**WARNING: The following page is a serious work in process.  We have made massive additions to our audio engine and are presently assembling all available information into one place.**

FFL supports two different ways to play a sound.  When simplicity is needed, (link to existing documentation).  However, more precision can be gained through the built-in class known as 'data/audio.'

data/audio allows sounds to be assigned to different categories called layers, each with its own customizable characteristics.  For instance, all sounds classified as "ambient" could be set to automatically have a randomized variance in pitch, while all sounds classified as "enemy" could be told to always play at half volume.  A core file, sound-info.cfg, houses a master list of both every layer and their associated parameters, and of every sound assigned to every layer.  Any sound not so designated will fall under a default layer.

_(sample code of layer definitions and sound assignments)_

The parameters that can be prescribed to a layer are;

_(list of all parameters and any definitions necessary)_

Each level can also set custom definitions for existing layers.  To do this, simply define the layers in the _(what section?)_ area of said level's .cfg file.

Note that the effects of a sound's layer only apply when called with data/audio.  If the sound is called with sound(), it will play in its unmodified form.

Below is the most basic example of data/audio:

lib.sound.play_sound(me, 'footstep')

The audio file extension does not need to be specified. If there are multiple sounds in the same folder with names that are nearly identical but ending in different numbers, such as footstep1.wav and footstep3.wav, it will play one at random.  The numbers do not need to be sequential; if there is no footstep2.wav, data/audio will never attempt to play a file by that name.

**EVERYTHING BELOW THIS LINE IS A PASTED QUOTE**

Frogatto has a built-in class at `data/audio` which wraps some built-in functions.  The way the built-in functions work is described below:

on another topic I should note that my underwater sound implementation uses this:

           audio.low_pass_filter({ q: 0.7, fc: 1000.0, peak_gain: 1.0 }),


This creates a filter to pass the audio through. We have a ton of possible filters that can be applied to mix layers or to an individual sound.  These include low_pass_filter, high_pass_filter, band_pass_filter, notch_filter, peak_filter, low_shelf_filter, high_shelf_filter, speed_filter, binaural_delay_filter.
all in all this allows for a ton of different possible effects.

typing audio.current_music is also pretty useful, will show you all the info about the currently playing track
and you can go e.g. set(audio.current_music.pos, 100.0) to set the current playing position
use this to jump to right before where the loop happens so you can test the transition is as seamless as you intend.

@Phanterm 🎭 alright I committed a fix which should let you do it. You do need latest Anura and Frogatto though. Anura hasn't built on the buildbot yet if you need binaries from there.

Basically you put loop settings for music in music_settings.cfg. You use loop_from to specify the exact point in the track to loop from, and loop_point to specify the exact point in the track to loop back to. You can not use loop_from if you want it to just loop when reaching the end of hte track.
@Phanterm 🎭 I made it so the title screen music (FrogattoTitle.ogg) just loops in a really tight loop around the beginning of the track so you can see an example.
you should naturally remove this when you no longer need it.


in the debug console type audio.status to see the current audio status including track position

@Jetrel / @Action Jack / @Phanterm 🎭 oh also in case it wasn't clearly, this new audio stuff also gives us support for loop points in sounds. You can specify loop_point a decimal value which specifies the exact point to loop back to after reaching the end
you can also specify loop_from if you don't want it to get all the way to the end before looping

So in sound-info.cfg is our database of sound events.
suppose you are going lib.sound.play_sound('tongueOut') and you want to duck the sound to 50% volume. Just go to that file and add this:

"tongueOut": {
    volume: 0.5,
}
If you want you can also do it on an individual file basis. e.g. you can go,

"tongueOut-1.wav": {
    volume: 0.5
}


This will override the 'event level' entry for this specific file.
also, every sound event is in a mix layer. If you want to add this sound to the 'character' mix layer do this:

"tongueOut": {
    layer: "character",
    volume: 0.5,
}
then you can add an entry for "character":

character: {
    volume: 0.3,
}


So the 'hierarchy' goes mix layer -> sound event -> sound file.
so if a setting is set in the mix layer it will get used unless it is specified in the sound event or the sound file.
by default sounds are in the "default" mix layer. You will see I put some parameters into it:

    default: {
        pitch_variation: [0.9, 1.1],
        volume_variation: [0.9, 1.1],
        volume: 1.0,
        delay: 0.0,
        embargo: 0.0,
    }
that does pitch and volume variations, so this means that now all sounds in Frogatto played through the new sound system will by default have a 20% range of both pitch and volume variation (this is probably going to be a tad on the high side and should be reduced)

-----
most important thing: previously the way to play a sound was e.g. sound('tongueOut' + 1d4 + '.wav'). Now do this: lib.sound.play_sound(me, 'tongueOut')
Jetrel - 06/29/2017
I'm flipping through the changes you made to frogatto playable. :open_mouth:
Denivarius - 06/29/2017
yeah I checked in frogatto playable as an example
Jetrel - 06/29/2017
This reminding me of a major feature wishlist item:
Denivarius - 06/29/2017
so if you go lib.sound.play_sound(me, 'tongueOut') it will look on disk and automatically choose a random matching sound
Jetrel - 06/29/2017
1] launch-time assertion of whether named sound files specified in a list like that are present
Denivarius - 06/29/2017
if you want to specify the exact filename still, e.g. lib.sound.play_sound(me, 'tongueOut1.wav') that is completely fine.
but very convenient just to specify the 'prefix'
Jetrel - 06/29/2017
@Denivarius  will it skip any "missing" files - like if Actionjack provided 1, 2, 3, and 5, but removed 4 for whatever reason (it was a take he didn't like when he exported the batch from protools)?(edited)

yeah that's fine. It just takes any files with that prefix
so you can name your files tongueOut1.wav or tongueOut-1.wav or tongueOut-savage-variation.wav and it's fine.
Jetrel - 06/29/2017
@Denivarius  so if he's got 1,2,3,5, we won't have a "no sound played" 20% of the time?
Denivarius - 06/29/2017
no
it'll choose one of those that are available.
Jetrel - 06/29/2017
Okay - the fact that it's a true prefix like that - I could see that causing problems.
Because we've got a lot of sounds that are more elaborate names of some base sound, and that base sound is some entirely different cue.
I.e. say "slide.wav" and "slide-gravel.wav"
Denivarius - 06/29/2017
in that case I suggest either calling it slide-base.wav or just fully specifying slide.wav when you play it
either way will work.
Jetrel - 06/29/2017
@Denivarius  yeahh - we're gonna have to audit the sound files to make sure there aren't any like that.
It's an awesome feature, for sure.
Denivarius - 06/29/2017
I don't think it'll be a big deal.
anyhow, the thing that's cool is now sounds can have 'parameters' attached to them: https://github.com/anura-engine/anura/blob/trunk/modules/gui/data/types/sound_types.cfg#L2-L9
GitHub
anura-engine/anura
anura - Anura Engine

that is the current set of parameters available
Jetrel - 06/29/2017
I actually thought when you first described it that it was just a system where it was [a-z][1-9][.wav|.ogg]


So in sound-info.cfg is our database of sound events.
suppose you are going lib.sound.play_sound('tongueOut') and you want to duck the sound to 50% volume. Just go to that file and add this:

"tongueOut": {
    volume: 0.5,
}
If you want you can also do it on an individual file basis. e.g. you can go,

"tongueOut-1.wav": {
    volume: 0.5
}


This will override the 'event level' entry for this specific file.
also, every sound event is in a mix layer. If you want to add this sound to the 'character' mix layer do this:

"tongueOut": {
    layer: "character",
    volume: 0.5,
}
then you can add an entry for "character":

character: {
    volume: 0.3,
}


So the 'hierarchy' goes mix layer -> sound event -> sound file.
so if a setting is set in the mix layer it will get used unless it is specified in the sound event or the sound file.
by default sounds are in the "default" mix layer. You will see I put some parameters into it:

    default: {
        pitch_variation: [0.9, 1.1],
        volume_variation: [0.9, 1.1],
        volume: 1.0,
        delay: 0.0,
        embargo: 0.0,
    }
that does pitch and volume variations, so this means that now all sounds in Frogatto played through the new sound system will by default have a 20% range of both pitch and volume variation (this is probably going to be a tad on the high side and should be reduced)

now ALSO, suppose during gameplay you want to 'duck' certain sound effects. Say you have a cut scene and you have foreground sounds and you want to duck ambient sound effects
you've put all the ambient sounds in the 'ambient' mix layer right?
Jetrel - 06/29/2017
I suspect that's unequivocally, altogether great.
(the ability to do global variations)
Denivarius - 06/29/2017
so go lib.sound.set_layer_volume('ambient', 0.3) <-- this will dynamically duck all sounds playing on the ambient mix layer.
right now controlling the volume of a mix layer is the only 'dynamic' feature we have, but we can add more things in the future. For instance, adding a reverb effect dynamically on any sounds on a certain mix layer.
Jetrel - 06/29/2017
Yeah, I'm just ...
this is amazing. :smiley:
Denivarius - 06/29/2017
also, I find the delay feature fairly useful in AA, you might too....
you can set delay to a very very precise value and it will delay playing the sound by that amount. It's accurate to a tenth of a millisecond. So you can use it to adjust exactly when a sound is played. ALSO you can set it to a negative value in which case it will skip the beginning of the sound.
so if you realized "ugh that sound has 100ms of silence at the start that we don't want" rather than edit the wav file just put delay: -0.1
and finally, embargo, not sure if you will find it useful in Frogatto. Basically if you have embargo set on a sound event, whenever that sound event plays it will be ignored if it is played against within that many seconds.
anyhow yeah hopefully all this will be useful. :)

-----

@Jetrel so that you understand, the way the old sound API worked was based around our language not really being able to do references to things very well. So you would start a sound and not really keep a reference to it. You could change sound volume or panning on all sounds your 'object' was playing, which was pretty hacky.

The way the new sound API works is you have an actual sound 'object'. You can go audio.sound('sfx.wav', { bunch of possible args }) to return a sound object. This sound object includes an API to look at and change all its parameters. Also you can call play() and stop() on it, or inspect it to see how far it is along at playing.

For convenience the API I put around it lets you just 'fire and forget' using a play_sound call which creates a sound object and then just plays it without keeping a reference. But for something like the sound coordinator you actually create a sound object, play it, but keep your reference to the sound object so you can manipulate it dynamically.

-----

@Action Jack let me just check that...
@Action Jack uh-huh you're actually right. :)
or aha! rather
@Action Jack okay so this is how it works, when you play a sound you can specify the layer the sound is in, a string like "atmosphere" or "player" or "enemy" or however you want to group sounds.
@Action Jack if you don't specify a layer, as in this case, it plays in the "default" layer
@Action Jack so check out the file data/sound-info.cfg
it contains parameters for things. You will see it sets the default layer to have pitch variation of 90-110%
@Action Jack so change that as desired
also note that data/sound-info.cfg can specify actual sound events, or can specify layers


@Action Jack so it's your choice. Choice #1 is to play it like this:

lib.sound.play_sound(me, 'sound-name', {
    layer: 'atmosphere',
    ...possibly other options...
})


Then in data/sound-info.cfg you can specify some additional options you want on all 'atmosphere' sounds
@Action Jack choice #2 is to just play it like this:

lib.sound.play_sound(me, 'sound-name')


Then in data/sound-info.cfg you specify its options:

"sound-name": {
    layer: "atmosphere",
    ...other options...
}