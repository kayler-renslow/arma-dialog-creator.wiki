### Absolute Coordinate Region
In Arma 3, **all** control positions are percentages rather than pixel values. If we say `x=0;` for a control, that control's position is at 0%. "What does that mean?", you may be asking. Below, you can see an image of the Controls Editor with no controls. The red box is the "Absolute Coordinate Region" and this is what determines where 0% and 100% reside.

The Absolute Coordinate Region will always have a 4:3 screen ratio and will always be centered. Depending on your screen resolution, the scale of this red box will shrink or increase in size. As you may guess though, x=0 will always be the left side of the box, y=0 will always be at the top of the box, x=1 will always be at the right side of the box, and y=1 will always be at the bottom of the box.

### "Small" UI Scale
![empty editor with small ui scale](http://i.imgur.com/5vA5vBH.png)

### "Large" UI Scale
![empty editor with large ui scale](http://i.imgur.com/JtYdREP.png)

## Issues with the Red Box

As you have probably already thought, not all computer monitors have a 4:3 screen ratio. In fact, if you view [this webpage](http://www.rapidtables.com/web/dev/screen-resolution-statistics.htm), you can see for yourself that a majority of people use a 16:9 ratio monitor. Therefore, x=0 is still on the left side of the red box, but it isn't on the full left side of the screen.

When you use a value for a position that is <0 or >1, the position will be placed outside the region. This is a big problem for people who don't have the same monitor resolution as the monitor the dialog author had because, as mentioned before, the red box differs in size. Placing a control at x=1.1 may be just a little bit right of the red box for some people and completely off the screen for other people. This really becomes apparent with different UI scales.

## "SafeZone"
SafeZone positions are a work-around to the problems described above. SafeZone positions are available as commands. The commands available are: safeZoneX, safeZoneY, safeZoneW, safeZoneH, safeZoneXAbs, and safeZoneWAbs. If you were to print the values of the commands, you might find that some are negative numbers. However, they are all still percentages for the red box. For instance, -1.3 == -130%.

### SafeZoneX
The percentage such that safeZoneX is equal to the left side of the computer monitor. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneX).

### SafeZoneY
The percentage such that safeZoneY is equal to the top of the computer monitor. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneY).

### SafeZoneW
The percentage such that safeZoneW is equal to the width of the computer monitor. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneW).

### SafeZoneH
The percentage such that safeZoneH is equal to the height of the computer monitor. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneH).

### Others that are only relevent for multiple monitor setups:
* **SafeZoneXAbs**: The percentage such that safeZoneXAbs is equal to the left side of the 1st computer monitor on the user's left. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneXAbs). If no mulitple monitor are used, will be equal to safeZoneX.
* **SafeZoneWAbs**: The percentage such that safeZoneWAbs is equal to the combined width of all computer monitors. Wiki documentation [here](https://community.bistudio.com/wiki/safeZoneWAbs). If no mulitple monitor are used, will be equal to safeZoneW.

## UI Scale
The available UI scales/sizes are: "Very Small", "Small", "Medium", "Large", and "Very Large". Each of the UI sizes will dictate the size of the Absolute Coordinate Region. Below, you will see two images. The first image is of two controls (green and blue static controls) with UI scale = 'Small'. The second image is with UI scale = 'Large'.
The green control has `x=0; y=0; w=1; h=1;` for position values.  
The blue control has `x=safeZoneX + safeZoneW * 0.16770834; y=safeZoneY + safeZoneH * 0.12777778; w=safeZoneW * 0.41145834; h=safeZoneH * 0.55;` for position values.

### "Small" UI Scale
![small ui scale](http://i.imgur.com/IoL3JuH.png)

### "Large" UI Scale
![large ui scale](http://i.imgur.com/W7BfyRI.png)

As you can see, the SafeZone positioned control (the blue one) stays right where it was originally. Meanwhile, the green control scaled with the red box (Absolute Coordinate Region). This is a perfect example of why SafeZone values are important.

## Arma's Wiki Documentation on SafeZone
This documentation is based off of this: [https://community.bistudio.com/wiki/SafeZone](https://community.bistudio.com/wiki/SafeZone)