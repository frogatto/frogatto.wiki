We've recently built a new sound system in Anura that allows for a number of significant feature improvements over our previous sound system.   For the time being, we're loosely collecting any and all info related to that in this document, which we'll try to format better, later.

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