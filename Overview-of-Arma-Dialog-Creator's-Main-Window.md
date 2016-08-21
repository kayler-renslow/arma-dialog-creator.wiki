# The View
Right off the bat, you can see this is nothing like you've ever experience in creating dialogs for Arma 3. This is intentional. Arma Dialog Creator is designed to give a new experience with creating dialogs; it is designed to remove as much dependence from header files as possible and get you working on what's important: THE DIALOG.

![arma dialog creator main window](http://i.imgur.com/ForZISw.png)

## Controls Editor
In the center, you can see the Controls Editor. The red box is where the [Absolute Coordinate Region](Arma Control Positions) is located. The canvas colors (selecting, grid color, absolute coordinate region box color, and canvas background color) can be changed via View->Change Colors.

If you want to learn about how to use the Controls Editor, [visit this place](Controls Editor).

## Controls Tree View
Along the right side of the main window, you can see 2 white areas. The top one is the Tree View for the background controls. The bottom one is for the main controls. Both Tree View's have the option to hide all controls. In between the two Tree View's is a horizontal bar. If you drag that, you can resize the Tree View's such that one is bigger than the other.

If you want to learn about how to use the Controls Tree View, [visit this place](Controls Tree View).

## Main Menu Bar
Along the top of the editor, you can see the Main Menu Bar. Listed below are each of the available menu items and the options they provide.

### File
This is the place to save, export, and close the current project.

### Edit
Here you can undo and redo as well as get a popup window showing all changes that have occurred. Besides undo and redo, this is also the place to edit existing macros.

### View
Here you can open the Arma Preview Window, toggle the Controls Editor grid, manipulate the Controls Editor canvas colors, change the Arma Dialog Creator's GUI into dark theme, set a background image for the Controls Editor, determine how the absolute coordinate region is rendered, manipulate the UI Scale, and switch to Full Screen.

**About the Dark Theme**  
The dark theme will convert all GUI elements in the Arma Dialog Creator to it's dark theme version. This property will be saved across all projects and will even persist into the project initialization window.

### Settings
This is where you can configure the directories for Arma 3 Tools and where the project.xml files are saved. Learn more [here](Configuring Directories).

### Create
This is the place to create new Macros and Custom Controls.

## Resizing the Main Window
The resolution of the Controls Editor will **always** be 16:9 ratio; this is to keep the calculations of the controls' positions correct. When you resize the main window, the canvas/editor will maintain the 16:9 ratio. Unfortunately, resizing will also create white-space below the editor depending on the size of the window. However, the main window does support Full Screen. To turn on Full Screen, go to the main menu along the top, click "View", and select "Full Screen". As mentioned before though, even in full screen, the Controls Editor will maintain a 16:9 ratio. If you use Full Screen on a computer screen that is not 16:9, there will be white-space below the editor.