Project exporting is the action of taking a Project and converting it into header files to be used with Arma 3. Not every part of a Project is exported, however.

Here is a list of things that will not be exported:
* Folders in the [Controls Tree View](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Controls-Tree-View)
* Control visibility
* Control enabled/disabled state
* Images and other files referenced in the Controls

## Export Order
Every Control and Custom Control Class will be exported to guarantee that their declaration order will not result in "Class Not Found" errors.

Example Class Not Found error:
```c++
class B : A {}; //will result in an error because A doesn't appear in the file first
class A {};
```

## Exporting Custom Control Classes
As mentioned [here](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Custom-Control-Classes), Custom Control Classes have 2 scopes: Workspace and Project.

**A Workspace scoped** Custom Control Class will be exported into their own header file. This file will be included in every exported Dialog and there will be a [header guard](https://en.wikipedia.org/wiki/Include_guard) to prevent duplicate class and macro definitions.

**A Project scoped** Custom Control Class will be written in the same file as the Dialog/Project they exist in.