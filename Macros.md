## TL;DR
* Macros are Project level values that can be assigned to [Control Properties](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#controlclass-control-classes).
* All Control Properties with a Macro assigned will set their values to the Macro value.
* If a Macro is edited, the Control Property value will update with the new Macro's value
* A Macro can only have 1 [Property Type](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#propertytype-property-type).
* A Macro is synonymous with a header define (`#define MACRO_KEY macroValue`)

## Macro Key
The Macro's key is all caps (to prevent PreProcessor related issues).

## Macro Type
The Macro Type determines what Control Properties can use the Macro. A Control Property can only use a Macro if the types match.

## Macro Value
The Macro value will be used as a Control Property's value. Any updates to the Macro's value will also happen to all linked Control Property values.

## Macro Comment
A Macro comment can be anything (usually used to describe what it's for). A Macro comment will be placed next to the exported header #define.

Example:
```c++
//This is the Macro comment
#define MACRO_KEY macroValue
```