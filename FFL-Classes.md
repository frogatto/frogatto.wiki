An FFL class is a definition of a type safe data type for use in FFL.

To define a class place a .cfg file with the class name under data/classes.

The file should be in the following form:

    {
        bases: ['base_class'], //(optional) the class this class is derived from.
        constructor: "....a formula goes in here...", //(optional) a formula which is executed when the class is created.

        properties: {
            property_name1: { ... }, //a property definition. See properties below.
            property_name2: { ... },
            ....
        }
    }

## Construction

A class instance is created using the FFL construct function. For instance,

     construct('example_class', { property_name1: property_value1, property_name2: property_value2 })

This will construct and return an instance of 'example_class' and run its constructor. Properties will be set to the values provided in the second argument. Properties do not have to be provided if they have a default.

## Properties

The main part of a class definition is a mapping of properties. A property definition may have the following fields:

    type: string (required): The FFL type of the property.
    access: string (private|public): Whether the property can be accessed from outside of the class. Properties with leading underscores are private by default other properties are public by default.
    default: The default value the property assumes. If neither this nor init is provided the property must be initialized when the class is constructed.
    init string: A formula which calculates and returns the value to initialize this property to.
    get: string: A formula which is called and returns the value of the property every time the property is read. Must evaluate to a type compatible with 'type'. This formula is supplied '_data' as the private state variable that can hold the value of the property. By default this property is equal to "_data".
    set: string: A formula which is called and executed as commands every time the property is written. Receives '_data' as the private state variable and 'value' as the value being set. By default this property is equal to "set(_data, value)"
    set_type: string: If set this allows the property to be set with a type different to 'type'.

## Property examples

Simple variable:

    life: { type: "int" }

This makes life an 'int'. It must be initialized when the class instance is constructed

Default value:

    life: { type: "int", default: 10 }

now life defaults to 10. Can still be overridden by a property in construct()

Initialization:

    life: { type: "int", init: "2d6" }

Now life is initialized by a roll of 2d6, unless life is provided in construct()

Use set to massage values.

    life: {
        type: "int",
        set_type: "int|string",
        set: "set(_data, if(value = 'full', 10, value = 'dead', 0, value is int, value, 5)); debug('life has been set to ' + str(_data))",
    }

A property which doesn't store state itself but relies on other state:

    is_dead: { type: "bool", get: "life <= 0" }

Since calculated properties like this are common, one can simply use a string instead:

    is_dead: "bool :: life <= 0"

