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
Because a Workspace can have multiple Projects, it may be necessary to share images or [Control Classes](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview)

### .adc Directory
The .adc directory stores things important to the Workspace. It is also the place where converted PAA images are cached. In other words: if a Project converts a PAA image, it will be stored in `WORKSPACE_DIR/.adc/resources/`. It is common that multiple dialogs use the same image, and since a Workspace is