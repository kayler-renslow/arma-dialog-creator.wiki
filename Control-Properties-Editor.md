![control properties editor](http://i.imgur.com/5WxgR71.png)

In the Control Properties Editor, you can edit each of a Control's [Control Properties](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview). This popup exists solely for editing Controls. 

## Editor Pane
![control properties editor pane](http://i.imgur.com/r2oBmec.png)

This GUI element is used for editing Custom Control Classes and a Control's Control Properties. The Editor Pane consists of all of the Control Property Editors needed for each Control Property. It also has a place for editing Nested Control Classes.

You can view documentation for each of the Control Properties by hovering the mouse over the menu button that contains the property name.

## Control Property Editor
A Control Property Editor is a single GUI element that edits 1 Control Property.

### \`NULL\` Value
![null value editor](http://i.imgur.com/d3gvKZc.png)

When a Control Property's value is undefined ("NULL"), the editor will often look like a button. A NULL value means that the Control Property won't be exported anywhere.

### Inherited
![inherited value editor](http://i.imgur.com/xqGv7JG.png)

The Control Property editor will have disabled input and will be tinted blue when its Control Property is using inheritance.

### Raw
![raw value editor](http://i.imgur.com/bA0D4Ey.png)

The [Raw](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#raw) value editor will allow you to enter whatever you want. The editor will have an orange border around it.

### Options
#### Show Value Type
This option will reveal the current Control Property's [Property Type](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#propertytype). It will display \`NULL\` when a value doesn't exist for the Control Property.

#### Use Default Editor
This option will clear the macro, if there is one. If the value is NULL, this option will also reset the Control Property Editor.

#### Reset To Initial
Will set the value to what it was at project load.

#### Set to Macro
Set the Control Property's value to a [Macro](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Macros).

#### Toggle Raw Value
With this option, you can convert the value into a [Raw](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#raw) value (or convert it back from one).

#### Clear Value
Use this option to set the Control Property's value to NULL.

#### Inherit
**(only appears when Control has an extend class)**  
Will set the Control Property's value to the extend class's value. This will have no effect if the Control Property doesn't exist in the extend class.

#### Override
**(only appears when Control has an extend class)**  
Removes inheritance.
