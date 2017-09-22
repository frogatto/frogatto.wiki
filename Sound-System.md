We've recently built a new sound system in Anura that allows for a number of significant feature improvements over our previous sound system.   For the time being, we're loosely collecting any and all info related to that in this document, which we'll try to format better, later.

Frogatto has a built-in class at `data/audio` which wraps some built-in functions.  The way the built-in functions work is described below:

on another topic I should note that my underwater sound implementation uses this:

           audio.low_pass_filter({ q: 0.7, fc: 1000.0, peak_gain: 1.0 }),


This creates a filter to pass the audio through. We have a ton of possible filters that can be applied to mix layers or to an individual sound.  These include low_pass_filter, high_pass_filter, band_pass_filter, notch_filter, peak_filter, low_shelf_filter, high_shelf_filter, speed_filter, binaural_delay_filter.
all in all this allows for a ton of different possible effects.

typing audio.current_music is also pretty useful, will show you all the info about the currently playing track
and you can go e.g. set(audio.current_music.pos, 100.0) to set the current playing position
use this to jump to right before where the loop happens so you can test the transition is as seamless as you intend.