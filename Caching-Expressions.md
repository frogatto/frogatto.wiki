When you have a chunk of FFL code which is running slowly, there are many options for optimizing it.  A very common idea that comes up is the notion that "if I've already done a complex calculation, why don't I just save the results of running it the first time?"  *Particularly* in Anura, because we're a mostly pure-functional programming environment, this strategy is actually viable; the way our FFL programming language works, when you run a function with specific inputs, you're guaranteed that it will yield the same results if you use those same inputs later.

This is a viable strategy any time you're programming something where cyclical behavior exists; if an object repeats the same behavior over and over (such as something 'orbiting' a piece of scenery, or periodically moving back and forth), it's likely to repeatedly do the same calculations over and over again.

Anura does do a small amount of automatic caching (static expressions that don't depend on anything else, such as `2 + 3` will have their result, `5`, cached), but more complicated expressions that rely on arbitrary game state will almost never be cached, because outside of very exceptional cases, it's safe to assume they won't ever yield the same result.   For exactly these 'exceptional cases', we provide a mechanism to allow you to tell it to cache calculations.

### Usage
Cache takes some expression, precalculates what it'll come out to for a bunch of different input values, and lets you look up these precalculated versions from the cache rather than actually crunching the expression.  This is similar to how "trig lookup tables" were done on old hardware that was very slow at calculating sin/cos/etc values - and indeed how renaisssance mathematicians did trig in the days before calculators (printed books filled with lookup values).

One subtle and important point that confused me (your humble writer here) is that — I assumed that if this were precalculated for, say, 360 different values (such as degrees), you'd have a constructor command for the cache where you'd immediately generate all 360 of those values right away, and then all queries of the expression from then on would be lookups.
 	
 Instead, we've actually got a fairly slick "lazy loading" system that fills the cache on demand - there's no initialization.  It only fills each of the 360 values one at a time, only when it finally comes time that each individual value is actually *needed*.  This prevents a 'stutter' when a new type of object becomes live in the game (since calculating a few thousand cached calculations could actually be rather slow), and also prevents you from precalculating anything you don't actually need.

### Syntax
In order to use a cache, you first need to declare a storage object (which will be declared as just a completely generic `object` type, and tell the engine it's going to be used, specifically, as an FFL cache.

This is how you would declare the storage:

```
	cache: { type: "object|null", default: null, persistent: false },
```

This is how you would initialize the storage:

```
on_load: "set(cache, create_cache())",
```

And then, to actually **use** the cache, you'd surround the expression you want to speed up, with the following (where C is the expression you want to speed up).

```
query_cache(A,B,C)
```

or

```
query_cache(cache_storage, cache_index, expression_to_evaluate)
```
The arguments are:

*  **A** — the cache storage object (representing where all the saved calculations are stored)
*  **B** — a cache-key/slot indicating where in the cache where we're going to store the results of argument C, and
*  **C** — an expression whose value we want, and which we'll get by either calculating it from scratch, or pulling it from the cache if it's something which we've already calculated.  The counterintuitive bit is the engine-level side-effect - if it hasn't calculated a value before, it'll give you the value, AND store it in the cache.
 
In a simpler (and less optimized) world, there would be no "B" parameter;  you'd have a C expression, and the cache-key for it would automatically be all "state-of-the-world" parameters passed into it.  Instead, we let the user define this on their own, eliding any of these parameters that are actually insignificant, which gives us a ton of additional leeway to optimize (and makes it so they don't have to rewrite C in a way that omitted all references to other properties in the local object they're working in, which would be a pain in the ass).  The danger here is that it gives the user plenty of room to hang themselves; C must in practice ACT like whatever's in B is a parameter being passed into it, even if that's not what we're actually doing, because if it doesn't have any mathematical correlation, everything goes bonkers and the cache will just be broken.

### Example

One of the canonical examples where we used to use this was in the hanging-platform code in Frogatto — we had some platforms the player could stand on which cyclically moved back and forth.  These had some additional aesthetic objects (ropes and pulleys appearing to hold them up) which also moved with them, which meant that the calculations to do this were rather complex.

We have since removed this specific usage, since in much later testing (after lots of engine optimizations) it ended up no longer being faster than just evaluating the expressions directly.  However, you can view the version of the code which used this [in this specific commit in our github repo](https://github.com/frogatto/frogatto/commit/1610bc412ed0e2e5154c15d50e425c1b4f575239).

Here's the process event from that platform object:

```
 on_process: "[
  	add(progress, actual_speed*(1-(stopped))),
  	if(_last_progress = null or progress != _last_progress or cycle = 1,
 	if(cache != null, query_cache(
 		cache, 
 		new_offset, 
 		setPos(newPos) where newPos = zip(list_tween(point1, point2, (sin(progress)+1)/2), [0, 0], a+b))))
  	] 
  	where new_offset = lib.math.round_to_decimal_precision( lib.math.decimal_mod(progress,360), 10.0 )
  	where magnitude_buffer = decimal(path_length/10)",
```

With regards to which parameters need to be passed into C:

In earlier versions of this particular usage, we had `mod(progress/360)` as B - but in C, we only had `progress`.  We also have a few other "parameters" in C:  `point1, point2`.  How can we get away with not using the same thing in both?  The trick is that `point1` and `point2` are known to be constant values, so they don't contribute uniqueness to the calculation, and `progress` is known to be a parameter being passed into a `sin()` function, so only values between 0 and 360 will ever yield unique results.
 	
We've subsquently changed this to have additional decimal precision, so we now have 3600 cache slots instead of 360, but the basic principle still holds.
 