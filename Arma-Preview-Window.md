![arma preview window](http://i.imgur.com/GNzTYlh.png)
The Arma Preview window is to show what the current Dialog will look like in Arma 3. The scale of the preview area and the background color/image is dependent upon the [Controls Editor](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Controls-Editor).

The Preview Window will allow you to click buttons and hover over Controls to show their tooltips. Note: the buttons will not invoke any event SQF code.

## Setting Focused Control
In the menu bar, there is the option to set the focused Control. This is the equivalent of invoking [`ctrlSetFocus`](https://community.bistudio.com/wiki/ctrlSetFocus) on a Control. There is also the option to "Reset" the focused Control, which means that the Preview Window will set the focused Control to the last Control that has property `default=true`.

## Known Visual Bugs That Probably Won't Get Fixed
* The font of Controls never changes
    * This will likely never get fixed because it would require licensing to the font files.
* When some images are scaled, they sometimes have a very small white edge.
    * Don't think there is much that can be done since all of the scaling is done through JavaFX's libraries.