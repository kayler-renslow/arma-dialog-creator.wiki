![controls editor](http://i.imgur.com/sn2agwU.png)

## Terminology
* "Disabled" and "Enabled"
    * A disabled Control will not render while the user is box selecting controls
    * A disabled Control will also put the Control in a disabled state in the [Preview Window](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Arma-Preview-Window)
* "Viewport Snapping"
   * Viewport snapping will change the Control's position values (x,y,w,h) to percentages based upon the [Absolution Coordinate Region](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Arma-Control-Positions) box. This means that "safeZoneX" and the like will be omitted from the position values.

## Overview
This editor is reduce the number of clicks and drags needed to edit the Controls. Some features may seem like bugs, but I can promise you they are features. :)

### Sticky Select
"Sticky select" means that when you have a selected Control behind another Control, the selection won't change when you click where the Controls intersect. The advantage of this functionality is that you don't need to constantly disable and enable controls while you are trying to select something behind another Control. Instead, just select it in the [Controls Tree View](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Controls-Tree-View), and then you can click and drag it without needing to disable other Controls.

Example:
In the following image, there are two Controls (one blue and another plum colored). Notice the movement cursor. If you were to click and drag where the cursor is in the image, the blue Control would be moved and the plum colored Control would remain unselected. If you wish to select the top-most control, check the keybinds below to learn how.
![sticky select movement](http://i.imgur.com/dCzbh7E.png)

Sticky select also comes with a really handy feature: scaling controls by the edge with the mouse. In the following image, you can see the mouse cursor has changed to the scaling icon. Also, note that the blue Control's boundaries are drawn over the plum colored control. The boundary only appears in the Controls Editor and will only be rendered when a Control is selected.
![border scale](http://i.imgur.com/bWVl3gA.png)



## Keybinds
LMB = Left Mouse Button  
RMB = Right Mouse Button

### Selection
* Double click LMB
    * Opens popup to edit Control
* Space+LMB
    * Selects the top-most Control (disables sticky select)

### Control Manipulation
The following keybinds apply to moving the control as well as scaling it:

* Hold shift
    * Snaps to "alternate snap"
* Hold alt
    * Disables snapping
* Hold x
    * Disables vertical movement
* Hold z
    * Disables horizontal movement
* Hold z and x for 1 second
    * Disables the selected control(s)
* Hold ctrl
    * Mirror the scale
* Hold s
    * Performs a square scale