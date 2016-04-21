A bedrock feature of any programming language is **Control Flow**; the ability to make a choice based on some state of the program, to either run one chunk of code, or run a different chunk of code.  All languages that have C as one of their inspirations (which is true of most en-vogue languages at the moment) tend to have a small group of similar commands like `for` loops, `if/else` statements, `switch` statements, `while` loops, etc.  I won't expect you to be familiar with any of those languages to understand this document, but if you are, it's well worth noting that how Anura handles this sort of thing is rather different.

We have at least two of the familiar control-flow statements, but because we're not an imperative programming language, we have a very different solution to the matter of "looping" - really, most usages of loops are done to take some data structure, and apply an operation to all members of that structure - such as doing something with all members of an array.  We use a functional-programming approach (like javascript programmers might be familiar with via libraries like `underscore` or `lodash`), where we instead use functions to do the job.

Our strict typing system does a lot of its type-checking and type-inference when handling these control-flow statements - they look at the expressions in the various clauses, and understand that the final type output by a control-flow statement has to be the same type.  They also recognize when a boolean expression in the test clause of a statement "rules out" a certain type (i.e. `if(my_var is not null, ...`), which allows the language to be aware that in our example there, the "do this if it was true" clause for the `if` statement can't ever have a `my_var` in it that's `null`, which means that from then on out, any code inside there never needs to do a safety check to see if it's `null`.


##if
The `if` statement is perhaps the most common control flow statement across most programming languages, and our `if` statement in Anura works about the way you'd expect - it tests a single boolean expression, and then runs one of two branches of code depending on whether that boolean was true, or false.  Unlike a number of C-style languages, we do **not** have any sort of `else if` clause.  If you find yourself needing such a thing, our `switch` statement is probably a better fit for your needs.  Because our `if` statements are just functions like everything else, you can freely nest them _ad nauseum_.

There are two forms of this; the second form is shorthand for those situations where there's only "something to actually do" if the condition is true.
```
if( bool expression, [any] true_clause, [any] false_clause ) -> [any]
```
```
if( bool expression, [any] true_clause ) -> [any]|null
```

##### In other words:

if( `this is not false` , `do this` , `otherwise do this` )

## switch
The switch statement in Anura fits the same role as the switch statement in C, Javascript and all the rest - and just like those same switch statements, its usage overlaps heavily with the use of `if`,`else if` ... `else if`,`else` chains.  We chose to not even allow `else if` chains as syntactic sugar, partly because out switch statement is much cleaner than in most languages (it doesn't have `break`/`continue` commands, and it doesn't have the concept of `fallthrough`).

Basically, the switch statement takes one expression (we'll call it **A**) and compares it to a whole series of other expressions, where each member of this series is paired with "stuff to do" if it ends up being the first one to be equal to "expression **A**".  There are two little subtleties - that first one I dropped there is a big deal; the switch statement is "first come, first-served"; it looks through them in order, and if more than one matches, only the very first one that matches gets evaluated.  All the others get left out.  The second subtlety is that there's a "default" clause - it's what happens if none of the series of possibilities matches.

Since it gets hard to read if you don't, we almost always tend to split switch statements onto multiple lines, with each of the 'pairs' of arguments together.  It's not required, but it's usually much easier to read.

```
switch( any primary_expression,
        any expression_1, any expression_1_clause,
        any expression_2, any expression_2_clause,
        default_clause) -> [any]|null
```


##### In other words:

switch( `compare this value to all the others`,

`if it was this`, `then do this stuff`,

`otherwise, if it was this, instead`, `then do this other stuff`,

`or, if it was neither of those, and was this instead`, `then do this stuff instead`,

`and if it didn't match anything at all, then do this`)

# Loops
So I mentioned above, that we don't have loops - we don't have `for(i=0;i<10;++i){}` or `while(i<10){}` or similar sorts of things that you might expect to find in javascript/C/etc.  Here's what we've got to fill some common needs:
##map (looping over all elements of a list)
The map operation takes a list of objects and evaluates a corresponding expression for each member.

There are two forms of our map function; in the first one, you provide the list and an expression, and within that expression, it's implied that the individual element being operated on (the iteratee) is called `value`.  This has a little problem, which is that if you've got more than one map operation nested inside itself, since they all call the iteratee by the same name, you can no longer refer to an iteratee of a parent because they all have the same name.  To get around this, we made a second form of our map function that has 3 arguments - the second argument is a string that will become the name of the value being operated on.

```
map([any] list, expression)
```
```
map([any] list, string name, expression) 
```

##### In other words:
map(`this list`, `with each element named this string`, `for each element in the list, execute this code here`)



===and

##### In other words:
`This` and `That`

results in either `true` or `false`. It's not actually a function, and so doesn't need commas. However, it deserves mention here because it short-circuiting - if This evaluates to false, then there is no point evaluating That. Since there is no point, That is not evaluated. Since code that is not evaluated can't crash, you can check if the index you're trying to access is actually *in* the list before trying to access it. For example, with a variable-length {{{list}}}, {{{index > 0 and index < size(list) and list[index] = value}}} results in {{{0}}} if the index is not equal to value or that element doesn't actually //exist//. If we just checked {{{list[index]}}}, {{{list}}} might not be that long and we'd crash the program.