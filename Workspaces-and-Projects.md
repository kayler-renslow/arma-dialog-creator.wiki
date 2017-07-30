## TL;DR
* A **Workspace** is simply a directory containing a set of **Projects**.
* A **Project** contains a *single* dialog.
* A Workspace can be thought of as a split-up `description.ext` file. However, a Workspace contains a lot more information than just Projects/dialogs.
* All image files paths are relative to the `WORKSPACE_DIRECTORY`, and not the Project!
  * If an image path was "thing.paa", and `WORKSPACE_DIRECTORY` was "C:/Users/User/Documents", the image path would resolve to "C:/Users/User/Documents/thing.paa".

## Workspace
A Workspace contains a set of Projects as well as an `.adc` directory. A Workspace will have a folder structure resembling the following:
```
WORKSPACE_DIRECTORY
├── .adc/
│   └── resources/
│   │   └── global_resources.xml
│   │   └── converted_paa_image.paa.png
│   └── temp/
│   └── custom_controls.xml
├── Project1/
│   └── project.xml
├── Project2/
│   └── project.xml   
```
Because a Workspace can have multiple Projects, it may be necessary to share images or [Control Classes](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview). Workspaces offer this functionality and you can learn more detail below.

### .adc Directory
The `.adc` directory stores things important to the Workspace. It is also the place where converted PAA images are cached. In other words: if a Project converts a PAA image, it will be stored in `WORKSPACE_DIR/.adc/resources/`. 

*Caution on PAA Conversion:* having every PAA image named something like "texture.paa" may cause the image converter to constantly overwrite the old converted PAA images. This may result in every image looking the same.

The `.adc` directory also holds temporary files that may be created from importing a description.ext. The temporary files are stored in `WORKSPACE_DIR/.adc/temp`.

Finally, the `.adc` directory also stores [Control Classes](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview) that can be mutated across all Projects in the Workspace. There can also be Control Classes local only to individual Projects as well. The described Control Classes are stored in `WORKSPACE_DIRECTORY/.adc/custom_controls.xml`. If you'd like, you can copy and paste that file to other Workspaces as well.

## Project
As mentioned before, a Project is stored in a Workspace. Every Project has its own save file named `project.xml`. This file contains all information about the dialog, export configurations, and misc settings. 

A Project will also store Macros, and [Control Classes](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview) that are visible only to the individual Project.

Every time a Project is saved, a `project.xml.backup` file will be created before overwriting the existing file. Also, if the application were to fatally crash, the application will attempt to save the project in a separate file named `project.xml.rescue`. If your Project ever gets corrupted, try and locate these files to help recover your Project.
