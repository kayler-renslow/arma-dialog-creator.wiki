# Project Initialization Introduction
When launching Arma Dialog Creator, the project initialization window will appear. You can see a tab pane across the top that will determine how a project is loaded. Currently, there isn't functionality to import a dialog from Arma 3.

## Creating a Project
Below, you can see an image of what the new project setup window looks like. Both "Project Name" and "Project Description" are optional fields and can be changed after the project is created.

![new project tab view](http://i.imgur.com/LKueS5H.png)

### Project Name
This is the name of the project. This name will **not** be the end class name of the exported dialog. The class name for the dialog will be determined when the project is exported. The project name will appear when you try to load an existing project. If "Project Name" is omitted, the current date will be used as the project name (e.g. "untitled 2016-7-2 9-41am" which means the project was created July 2, 2016 at 9:41am).

### Project Description
Project Description is only used when the project is exported to Arma 3 header files. The description will be placed in a comment. This field can be anything you want it to be to describe what the exported dialog does.

## Opening an Existing Project
Loading/opening an existing project is different than importing. Opening an existing project loads an .xml format save which is unique to Arma Dialog Creator. All project.xml files are saved in a directory, and that directory is saved in one master directory of all created projects. Below, you can see what the project initialization window looks like when selecting "Open" in the tab pane.

![open project tab view](http://i.imgur.com/or1Sfb9.png)

You can see that there only is 1 discovered project in the master save directory. If you wish to load a project.xml outside the master directory, you can locate it by clicking on the "Open from file" button.

If you wish to learn more about the master directory, click [here](Configuring Directories).

## Exporting a Project
_todo_


## "Why Projects?"
Projects are a modular way of handling all types of Arma 3 displays. A display can be a title, dialog, or just a "display". Since each of those use the same format for displaying them, you can have a project that is a title, dialog, or a display. When you choose to export the project as a dialog, you will get to choose the idd and other things.

Also, a project is more than just a Arma 3 display/dialog, it's a place to store converted .paa images, the tree structure of the controls tree view, and more.