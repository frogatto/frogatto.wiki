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