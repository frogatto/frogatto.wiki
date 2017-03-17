A bedrock feature of any programming language is **Control Flow**; the ability to make a choice based on some state of the program, to either run one chunk of code, or run a different chunk of code.  All languages that have C as one of their inspirations (which is true of most en-vogue languages at the moment) tend to have a small group of similar commands like `for` loops, `if/else` statements, `switch` statements, `while` loops, etc.  I won't expect you to be familiar with any of those languages to understand this document, but if you are, it's well worth noting that how Anura handles this sort of thing is rather different.

We have at least two of the familiar control-flow statements, but because we're not an imperative programming language, we have a very different solution to the matter of "looping" - really, most usages of loops are done to take some data structure, and apply an operation to all members of that structure - such as doing something with all members of an array.  We use a functional-programming approach (like javascript programmers might be familiar with via libraries like `underscore` or `lodash`), where we instead use functions to do the job.

> ##### Hint:
> Our strict typing system does a lot of its type-checking and type-inference when handling these control-flow statements - they look at the expressions in the various clauses, and understand that the final type output by a control-flow statement has to be the same type.  They also recognize when a boolean expression in the test clause of a statement "rules out" a certain type (i.e. `if(my_var is not null, ...`), which allows the language to be aware that in our example there, the "do this if it was true" clause for the `if` statement can't ever have a `my_var` in it that's `null`, which means that from then on out, any code inside there never needs to do a safety check to see if it's `null`.


## if
The `if` statement is perhaps the most common control flow statement across most programming languages, and our `if` statement in Anura works about the way you'd expect - it tests a single boolean expression, and then runs one of two branches of code depending on whether that boolean was true, or false.  Unlike a number of C-style languages, we do **not** have any sort of `else if` clause.  If you find yourself needing such a thing, our `switch` statement is probably a better fit for your needs.  Because our `if` statements are just functions like everything else, you can freely nest them _ad nauseum_.

There are two forms of this; the second form is shorthand for those situations where there's only "something to actually do" if the condition is true.

##### Syntax:
```
if( bool expression, any true_clause, any false_clause ) -> any
```
```
if( bool expression, any true_clause ) -> any|null
```

> ##### In other words:
> if( `this is not false` , `do this` , `otherwise do this` )

## switch
The switch statement in Anura fits the same role as the switch statement in C, Javascript and all the rest - and just like those same switch statements, its usage overlaps heavily with the use of `if`,`else if` ... `else if`,`else` chains.  We chose to not even allow `else if` chains as syntactic sugar, partly because out switch statement is much cleaner than in most languages (it doesn't have `break`/`continue` commands, and it doesn't have the concept of `fallthrough`).

**Basically, the switch statement takes one initial expression and compares it to a whole series of paired "things to compare it to" and "stuff to evaluate if the comparison matches".**


Since it gets hard to read if you don't, we almost always tend to split switch statements onto multiple lines, with each of the 'pairs' of arguments together.  It's not required, but it's usually much easier to read.

##### Syntax:
```
switch( any primary_expression,
        any expression_1, any expression_1_clause,
        any expression_2, any expression_2_clause,
        default_clause) -> any|null
```


> ##### In other words:
> ```
> switch( compare this value to all the others,
>           if it was this,                                       then do this stuff,
>           otherwise if it was this,                             then do this other stuff,
>           or if it was neither of those and was this instead,   then do this stuff instead,
>           and finally if it didn't match anything at all,       then fall back to doing this
>       )
> ```

##### Notes/Examples:
Here's a simple example where, based on a made-up variable representing our current `character_status`, we choose to call one of 3 different made-up functions that make our character do whatever's appropriate for the situation.
```
switch(character_status,
        'attack', fire_attack(),
        'defend', defend(),
        do_normal_behavior() )
```

 - The switch statement is "first come, first-served"; it looks through them in order, and if more than one matches, only the very first one that matches gets evaluated.  All the others get left out.
 - There's a "default" clause as the very last (optional) clause - it's what happens if none of the series of possibilities matches.  Naturally, since the clauses come in pairs, you can tell if the last clause is the default or not because it'll be an even-numbered parameter (since there's always a first comparison parameter, plus a bunch of pairs, and those together would always add up to an odd number of parameters).
 - Remember that FFL is not an imperative language, and everything resolves to a value.  The switch statement is NOT just for selecting one item from a list of commands to execute.  The switch statement just selects a single **expression** - it doesn't have to be commands!  Because it's much less verbose than the switch statement in many other programming languages, using the switch statement to choose different values based on input is a very common usage.

Here's a simple example of that:
```
switch(difficulty_as_integer,
        0, 'casual',
        1, 'challenging')
```
This would be equal to either `'casual'`, `'challenging'`, or `null`, depending on what difficulty_as_integer was equal to.

It's best to think about the comparison being made as a simple boolean equality operation;  that is, if your initial expression was called `A`, and the others were `B`, `C`, `D`, etc - all you're doing is running a series of `if(A = B, this)` `if(A = C, that)` expressions one after another, stopping with the first one that's true.  You can, therefore, compare against more complex values.  Here's an example of that where we've decided to actually populate that character-status expression referenced above, by using a switch statement:
```
properties: {
  character_status: "switch(true,
                              hitpoints > 75, 'attack',
                              hitpoints <= 75 and hitpoints > 25, 'defend',
                              'normal')
                    ",
}
```
This just compares `true` to a series of boolean expressions; thus simply grabbing the first one that's true.


# Loops
So I mentioned above, that we don't have loops - we don't have `for(i=0;i<10;++i){}` or `while(i<10){}` or similar sorts of things that you might expect to find in javascript/C/etc.  Here's what we've got to fill some common needs:
## map (looping over all elements of a list)
The map operation takes a list of objects and evaluates a corresponding expression for each member.

There are two forms of our map function; in the first one, you provide the list and an expression, and within that expression, it's implied that the individual element being operated on (the iteratee) is called `value`.  This has a little problem, which is that if you've got more than one map operation nested inside itself, since they all call the iteratee by the same name, you can no longer refer to an iteratee of a parent because they all have the same name.  To get around this, we made a second form of our map function that has 3 arguments - the second argument is a string that will become the name of the value being operated on.

##### Syntax:
```
map([any] list, expression)
```
```
map([any] list, string name, expression) 
```

> ##### In other words:
> map(`this list`, `with each element named this string`, `for each element in the list, execute this code here`)

##### Notes/Examples:
Map really has two major different 'ideas' it tackles - it tackles the idea of "doing something to every element of a list" (for example, finding every enemy of a certain type on the level, and sending a command to them).  Here's a really simple example - if we wanted to issue a deletion command to everything on the current level in Anura (including the player!), we could run the following:

```
map(level.chars, remove_object(value))
```

However, map isn't just for issuing commands – it also allows you to just build a list, and let _something else_ do something with it.  All it returns is a list of expressions; those expressions don't have to be `command` expressions.  A common use of this is to extract some single thing from much more complicated objects.

For example, let's say we're making a game where we have some reason to care about the current 'fraction' of hitpoints all enemies have - perhaps for our example's sake, our main character is thematically some sort of 'bloodthirsty berserker' who gets some sort of bonus when enemies are wounded.  For further example's sake, the character trait is agnostic to who it is that's actually hurt; it just matters that something is, somewhere on the level.  So we want to grab a list of all enemies anywhere, and extract their current HP fraction.

```
map(level.chars, value.hitpoints / value.max_hitpoints)
```
This might result in something like the following, if we had 4 objects on the level:
```
[ 0.8, 0.35, 1.0, 1.0 ]
```

What we do with that list later is up for grabs - we could sort it, and maybe use the highest one to calculate our bonus; we could average them out - it doesn't matter.  The important thing is just knowing how to get the list in the first place.  It's an ingredient in later calculations.


## range (get a list of integers)
`range` isn't super useful on its own (though it definitely _has_ uses); it really shines when combined with `map`.  `range` is a very simple function that allows you to get a list of integers.  It's got two forms; the first form gives you a list of integers from 0, that's a certain length long.  The second form lets you specify where this list starts, rather than starting it at zero.

##### Syntax:
```
range(int length)
range(int start, int length)
```

##### Notes/Examples:
`range(4)` would give you: `[0,1,2,3]`

`range(2,4)` gives you: `[2,3]`

## map & range (doing something a certain number of times)
A really common use of loops is doing something a fixed number of times - for example, if you were making a 'shotgun' attack for a simple shooting game, you might want to spawn five 'bullet' objects.  In quite a few programming languages, you would use a loop to do this - you'd loop five times, and run a spawn command each time.

In Anura, you can accomplish the same thing by mapping over a range.  Map will do something once for each member of a list, and range gives you a dead-simple way to make a list that's a certain length.  If you put them together, you've got a way to do something 'a certain number of times'.  So for example, to spawn our five bullets:

```
map(range(5), spawn('my_bullet', x, y, facing))
```

This line of code, however, would just leave all five of these objects sitting on top of each other - they'd look to the player like just one object since they'd perfectly overlap.  So let's say for the sake of argument that we're a side-on platformer and these shots need to move in the X direction.  We can give them some random velocity that will be different for each bullet.

```
map(range(5), spawn('my_bullet', x, y, {facing: facing, velocity_x: 300, velocity_y: 100 - 1d200}))
```

So this is a viable thing to use in a real game - you've got a scatter shot of random projectiles in front of the player.  However, let's say we we don't want them to be random - let's say we want them to be a perfectly even spread pattern, as was common in a lot of older arcade/console titles (like, say, Contra's classic spread-shot gun).  Well, in order to do this, we have to involve "which item I am in the list" as part of the calculation.

The trick is - what we're using is just a `map`, so the built-in expressions `map` always provides, `value` and `index` are there to be used.  We gave them a vertical spread, and if we want to control it, we can _make it depend on the index they had in the list_.  That's the key trick here - you're not just doing something a certain number of times, you can deliberately act in a different way on each step.

```
map(range(5), spawn('my_bullet', x, y, {facing: facing, velocity_x: 300, velocity_y: -100 + (200/5)*index}))
```


## filter (winnowing a list down to very specific things)
A very common use of loops in most programming languages, is to take a list of objects, and build a second list that gets rid of all but certain special kinds of objects - usually so you can issue a command only at certain things.  For example, it's very common in games to have some objects that are inert scenery, and other objects that are interactive enemies.  You might wish to issue commands to "everything on the level" ... except to only do so "if it happens to be an enemy".

Our filter command takes a list, and a criterion; it returns a smaller list with only the parts that are true for that criterion.

##### Syntax:
```
filter([any] list, expression)
```
```
filter([any] list, string name, expression) 
```

> ##### In other words:
> map(`this list`, `with each element named this string`, `for each element in the list, execute this code here`)

##### Notes/Examples:
Riffing off the example given in the intro paragraph, here's a filter command that gives you only the objects on the level whose `team` property is set to `'enemy'` (note that team isn't a built-in property; it's just something a particular modder may have created).
```
filter(level.chars, value.team = 'enemy')
```

For a much simpler example featuring a list of numbers, consider:

`filter([0,1,2,3,4,5,6,7], value > 3)` would give you: `[4,5,6,7]`