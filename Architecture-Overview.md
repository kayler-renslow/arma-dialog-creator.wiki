Here is a very brief description of Arma Dialog Creator's architecture. Each header describes a Java class with a user-friendly name in quotes.

## ArmaDisplay ("Arma Dialog", "Arma Display", or just "Dialog")

## ArmaControl ("Arma Control" or just "Control")
An Arma Control is a control that is used for an dialog. It will always have a `type` Control Property as well as `x`, `y`, `w`, and `h`.

An Arma Control also has all the functionality of a Control Class.

When an Arma Control extends/inherits from a Control Class, the Control Properties will be matched by name; it doesn't matter if a Control Class marks a Control Property as optional or required. This inheritance "rule" also applies to nested Control Classes.

## ControlClass ("Control Class")
A Control Class has 4 characteristics:
1. Required Control Properties
    * These **must** have a value assigned.
2. Optional Control Properties
    * These can have values, but Arma won't freak out if they aren't present.
3. Required nested Control Classes
    * These are nested **required** Control Classes
3. Optional nested Control Classes
    * These are nested optional Control Classes

The nested Control Classes of a Control Class has a recursive definition. This means that nested Control Classes have their own required Control Properties, nested Control Classes, etc.

Control Classes also have inheritance. A Control Class can extend another Control Class to inherit Control Properties so that you don't have to redefine them for every single Control Class.

You can think of a Control Class as any header class definition. Example:

**Figure 1**
```c++
class SomeOtherClass {
    inheritMe=0;
    property1=0;
};

class MyClass : SomeOtherClass {
    property1=3.1415;
    
    class NestedClass {
        nestedClassProperty = "hi";
    };
};
```

In the example above, there are 2 Control Classes: `SomeOtherClass` and `MyClass`. `SomeOtherClass` has 2 Control Properties: `inheritMe` and `property1`. `MyClass` has 1 Control Property, `property1`, as well as 1 nested Control Class `NestedClass`. From the header code, it isn't clear what Control Properties are required, optional, and what nested Control Classes are required and optional.

Because a Control Class is really just a header class, you can just assume everything is optional (which is why importing header files makes everything optional). When it comes to Arma Controls, they can specify what information is required and what is optional.

### Control Class Inheritance
Take note that `MyClass` is also extending `SomeOtherClass` (this is what the ':' does). Because of this extension, `MyClass` will also have `inheritMe` available. This is called inheritance (`MyClass` inherited `inheritMe`).

Also, it can be noted that `MyClass` and `SomeOtherClass` have 1 Control Property in common: `property1`. Because `MyClass` has `property1` explicitly defined, `MyClass` will **not** inherit from `SomeOtherClass`. This is called overriding (`MyClass` is overriding `property1`). Because `MyClass` has `property1` overridden, `property1` will have `3.1415` as the value instead of `0` (`0` is `SomeOtherClass.property1`'s value).


## ControlProperty ("Control Properties")

## SerializableValue ("Control Property Value" or just "Property Value")

## PropertyType ("Property Type")