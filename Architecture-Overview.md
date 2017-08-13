Here is a very brief description of Arma Dialog Creator's architecture. Each header describes a Java class with a user-friendly name in quotes.

## ArmaDisplay
> "Arma Dialog", "Arma Display", or just "Dialog"

A Dialog is the result of exporting a Project. A Dialog contains 2 sets of Controls: one set is called Background Controls, and the other is called Main Controls or just "Controls".

## ArmaControl
> "Arma Control" or "Control"

An Arma Control is a control that is used for an dialog. It will always have a `type` Control Property as well as `x`, `y`, `w`, and `h`.

An Arma Control also has all the functionality of a Control Class.

When an Arma Control extends/inherits from a Control Class, the Control Properties will be matched by name; it doesn't matter if a Control Class marks a Control Property as optional or required. This inheritance "rule" also applies to nested Control Classes.

## ControlClass
> "Control Class"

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

## ControlProperty
> "Control Property"

A Control Property has 2 parts: a name and a value. The name can be something like `x` or `tooltip` and the value is a Serializable Value.

Example: `x=1;` is a Control Property with name `x` and Serializable Value with `1` as its plain text.

## SerializableValue
> "Control Property Value" or "Property Value"

A Serializable Value is how Arma Dialog Creator stores plain text. Every Serializable Value can be converted into text to be written to a file (hence the "Serialization" part of the word). A Serializable Value can be written to Arma Dialog Creator's project.xml files and be exported into a header file to be used with Arma 3.

A Serializable Value also often splits text into parts for more predictable storing. An example of this splitting is with Color. A Color Serializable Value will be split into 4 parts: red, green, blue, and alpha. Each once of those parts is a number and will be stored separately internally in a Serializable Value. The Color Property type also lets the Project exporter know that these 4 parts are really just array values. So, the Project exporter will export `{0,0,0,1}` for example, which is red=0, green=0, blue=0, alpha=1.

### Conversion
A Serializable Value can be converted into a different Serializable Value with a different Property Type. Not every Serializable Value can be converted though. There is currently no functionality to convert a Control Style to an Integer and complications arise when trying to convert a Raw into something else.

#### Converting Raw
There is functionality to convert a Raw into a different Property Type, but it can only convert if the Raw value has context of what it's originally supposed to be.

To understand how the context works for Raw, lets use an example. Suppose we have a Serializable Value `1` with Property Type Integer. We then convert that Integer Serializable Value into a Raw one. This Raw value will have the context that it was once an Integer, so we can convert that Raw value back into only an Integer no matter what the value is inside the Raw (the Raw value can change from `1` to `jiggly "puff"` for example). A way to get the case where there is no context for the Raw is creating one using a Macro.

## PropertyType
> "Property Type"

A Property Type determines how a Serializable Value is edited (it determines the editor). A Property Type also determines how a Serializable Value is exported to header. For example, the String Property Type has quotes surrounding the Serializable Value upon export. Below are a few of the Property Types that have clarification to how the application handles them.

### Raw
"Raw" Property Type means what ever the Serializable Value's value is, that is what is exported. A Serializable Value with Raw Property Type can often make the application perform in weird manners; An example of this is: if x,y,w, or h have a Raw value, the Control will not change it's location when the screen resizes or when x, y, w, or h are changed.

Example output: suppose we have a Control Property `x` with a Serializable Value `{1,MACRO`, then the exported version would be `x={1,MACRO;`. Notice how the exporter doesn't care at all that the written value makes no sense.

### Integer and Floating Point Number
An Integer is a number without a decimal point (i.e. -1,0,1,2 but not 1.1 or -0.1). A Floating Point Number is any number. It can have a decimal point.

Both of these types can have some SQF inside them. The amount of SQF is very limited and evaluation of the SQF is magnitudes slower than Arma 3. You can read more about Arma Dialog Creator's Mini SQF Evaluator [here](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Mini-SQF-Evaluator).

### Array
An Array is an array of Raw Serializable Values (see Raw Property Type above). There is no "nested" array feature, however, you can just write a nested array in one of the array's values.

### Image
An Image Property Type is equivalent to a String. This Property Type exists to have a specialized editor for locating image files (.png, .paa). With this Property Type, there is also the added functionality that you can have a value be equal to a file path anywhere on your computer and the Project exporter will output a relative path where the anchor point is the export directory.

For example, suppose we have an image located at `C:\Users\User\image.paa` and the export directory (the folder where the project is being exported to) is located at `C:Users\User\ArmaDialogCreatorExport\`. The Project exporter would then export this value: `../image.paa`.

**Note on the path relativism:** if you have the export directory on a different drive than drive where the image is at, the path can't be made relative (i.e. can't have a relative path from C:\Users\ to D:\Dir).

### SQF
SQF Property Type is equivalent to String. This Property Type is to help make it clear that the String contains SQF code that will be evaluated.

### Control Style
Control Style is equivalent to Integer or Floating Point Number. However, it is very hard to communicate what `style=144+2048;` means. It is even harder to decipher what `style=2192;` stands for! This problem is solved by given the Control Property `style` its own type. So, instead of reading `144+2048`, you can read it as `Picture, Keep Aspect Ratio` and have documentation on each style as well.