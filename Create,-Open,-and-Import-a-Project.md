When launching Arma Dialog Creator, you will need to set a Workspace and load a Project. Read more about those [here](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Workspaces-and-Projects). 

## Choose Workspace
This is the first part of the wizard and where you locate a Workspace. This first step will determine what projects you will be able to load in the next step.

![choose workspace](http://i.imgur.com/AdKAulQ.png)

## Project Setup
This is the last step to begin editing a dialog. There are three options to get started: creating a new project, loading a project, and importing a project.

### Creating a Project
Below, you can see an image of what the new project setup window looks like. Both "Project Name" and "Project Description" are optional fields and can be changed after the project is created.

![new project tab](http://i.imgur.com/Rqqmc9D.png)

#### Project Name
This is the name of the project. This name will **not** be the end class name of the exported dialog. The class name for the dialog will be determined when the project is exported. The project name will appear when you try to load an existing project. If "Project Name" is omitted, the current date will be used as the project name (e.g. "untitled 2016-7-2 9-41am" which means the project was created July 2, 2016 at 9:41am).

#### Project Description
Project Description is only used when the project is exported to Arma 3 header files. The description will be placed in a comment. This field can be anything you want it to be to describe what the exported dialog does.

### Opening an Existing Project
Loading/opening an existing project is different than importing. Opening an existing project loads an .xml format save which is unique to Arma Dialog Creator. 

When you attempt to open an existing project, only projects in the current Workspace will be visible. If you wish to load a project.xml outside the Workspace directory, you can locate it by clicking on the "Open from file" button.

![open project tab](http://i.imgur.com/aMFzbEb.png)

### Import a Project
![import project tab](http://i.imgur.com/4R7soll.png)
If you wish to import a Project from an Arma 3 description.ext file, this is the spot for you. This option will create project.xml files for each dialog converted in the import process. The projects will be saved to the previously set Workspace directory.

**Caution:** Import from multiple description.ext files in the same Workspace should be thought of as concatenating 2 description.ext files into 1; There may be duplicate class names, which will create problems in your Projects!