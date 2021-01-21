Formulas can be used in Anura to affect the game state by generating **commands** which have an effect.

For instance, the set function can be used to generate a command to modify the state of a property:

    set(x, 5)

The formula is evaluated, and generates a **command** which will set the 'x' property to 5.

During evaluation of a single formula, game state is static and unchanging. Only when the command is executed -- an operation completely discrete from evaluating the formula -- will game state change. A formula can return multiple commands in a list:

    [
      set(x, y),
      set(y, x),
    ]

This list contains two commands. Both commands are created when the formula is evaluated. Then they are **executed**, one after the other. If 'x' was 5 and 'y' was 10 before the formula was evaluated we would get two commands from the formula:

    SET 'x' TO 10
    SET 'y' TO 5

Since the commands are created before either is executed, we can see this formula will successfully swap the values of x and y.

## Pipelines

Anura allows easy creation of command pipelines using the ; operator. A command pipeline consists of a command to execute along with a formula to evaluate and execute after the command is completed. As a simple example,

    set(x, y) ;
    set(y, x)

Given the same starting conditions, y = 10, x = 5 as previously, When we evaluate this formula we will get the following command:

   SET 'x' TO 10, THEN EVALUATE "set(y, x)" AND EXECUTE IT

We can see this will result in both x and y being 10.

Pipelines also allow introduction of variables:

    let n = 5;
    if(x, add(n, 2));
    debug(n)

## Pipeline Suspension

A command pipeline can be suspended, or put to sleep. This defers its execution until some later time. For a simple example,

    debug('ABOUT TO SLEEP...');
    sleep(5.0);
    debug('WOKE UP')

This will output ABOUT TO SLEEP... then wait 5 seconds before outputting WOKE UP. Importantly, all other command pipelines, and the rest of the game engine continue on. This command pipeline is simply suspended for that amount of time.

This is very useful when presenting cut scenes and animated sequences. For instance, one can imagine,

    frogatto.say("Well...");
    frogatto.scratch_head_animation();
    sleep(3.0);
    frogatto.say("I say now...");
    frogatto.walk_to(50, 100);
    sleep_until(frogatto.x > 30);
    frogatto.say("I don't like this much at all")

Note the sleep_until() call. This function keeps the pipeline suspended until some condition is met.

Certain commands are **blocking** commands. A blocking command keeps the command line suspended until it finishes. For instance, animate() has a blocking mode:

    animate(me, {
        x: 50,
    }, {
        duration: 20,
        sleep: true,
    }) ;

    animate(me, {
        y: 100,
    }, {
        duration: 20,
    })

The sleep: true parameter to the first animate() call causes the command to block. This means the object will move to x=50, THEN animate to y=100. If sleep was false (the default) then both animate commands would be initiated at once and the object would move diagonally to x=50, y=100

Command pipelines may also be canceled using the cancel() call:

    frogatto.walk_to(200, 50) ;
    sleep(2.0);
    if(not enemies_in_range, cancel());
    frogatto.say("The road ahead looks dangerous...")

Calling cancel() simply suspends the pipeline permanently. It will never continue. A command pipeline is automatically suspended if the object it is attached to is paused or removed from the level. It is canceled if the object it is attached to is destroyed.

## Parallel sleeps

A slightly esoteric convenience is the ability to suspend a command pipeline in multiple ways at once. For instance,

    frogatto.walk_to(100, 50);
    [sleep(5.0), sleep_until(frogatto.x > 80)];
    frogatto.say("Hello!")

If the sleep()/sleep_until() calls had a ; between them they would occur sequentially, first we would suspend for 5 seconds. Then until frogatto.x > 80. However, when given in a list they occur in parallel. This means that Frogatto will not say Hello until 5 seconds have elapsed AND frogatto.x > 80. When both these conditions have met he will say hello.