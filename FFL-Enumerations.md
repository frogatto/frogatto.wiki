## Quickstart

Let's suppose you are implementing a function which enables an object to move to a location, but you want to pass a field indicating the method the object uses to move, out of several possibilities: walking, running, or jumping. This is a perfect use case for using an enumeration, or enum.

    move_object: "def(int target_x, target_y, enum {walk, run, jump} method) ->commands
        if(method = enum walk, debug('object is walking'),
           method = enum run, debug('object is running'),
           method = enum jump, debug('object is jumping'),
           debug('Unreachable code')
        )
    "

You can call this function like this:

    move_object(10, 20, enum walk)

Note that something distinctive about Anura's use of enums is you don't have to define your enum separately before you start using it. You can easily just specify an anonymous enum. It is possible you would want to define an enum type in types.cfg, e.g.:

    MoveType: "enum {walk, run, jump}",
    GroundMoveType: "enum {walk, run}",

Note that in this case, `GroundMoveType` is convertible to `MoveType`, but `MoveType` is not convertible to `GroundMoveType` (because it might be a jump).

## Details

The `enum` type is a separate, distinct type. An enum is not directly convertible from or to any other type. An enum type is created using the syntax,

    enum {A, B, C, ...}

Where A, B, C are identifiers that meet the standard requirements for identifiers.

Note that the `enum` keyword is also used in an expression to create an enum value.

   `enum A`

Note that there is protection for mis-typing an enum. For instance,

    is_aerial: "def(enum {walk, jump, run} move_type) ->bool
        move_type = enum jmp
    "

This would trigger a strict-mode error since we are comparing an expression of type `enum{walk,run,jump}` to an expression of type `enum{jmp}` and completely disjoint enums are considered incompatible with each other.

Enums can be converted into strings via `enum_to_string(enum)`.