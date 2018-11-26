 This page describes the functionality of script(s) responsible for changing the order of rendering of game objects. The reason for this feature to be added is because there are several game objects, which the player sprite can appear in front of or behind. If they remained in the same order, it would ruin the illusion of 3D space.

### Usage

 To use this script, you need to create a parent game object for any game object(s), which should position itself based on the relative position towards another game object. After all game objects, which should change their order, are located under this parent game object, attach _Object/RenderOrderer.cs_ script as a component to the parent game object. 

 This action will also attach new _Sorting Group_ to the parent group object (unless it already contains one). The script will change the values of this component. You can change the _Order in group_ value if needed because it will not change.

 Once you have done all of the previous steps, set the reference to the _Orientation target_ in the script to the game object, to which all affected game objects will position themselves.

### References scripts

* _Object/RenderOrderer.cs_

### Functionality

 The script will first look for _Sprite Renderer_ components in all children of the parenting game object and compute the upper or lowermost point along the vertical axis. 

 Afterward, it will check the relative position of the _Orientation Target_ on every _Udpate_ call. If it moved below the lowest point and the sorting layer has a value of _foreground_, the whole group will advance to the _background_ layer. 

 Similarly, if the _Orientation Target_ moves beyond the highest point and group is in _background_ it will move to _foreground_.

 The group will remain its current sorting layer while the _Orientation Target_ moves in between the lowest and the highest point.

 Please note, that right now the values of _foreground_ and _background_ layer are set as constants. We decided to use this approach because currently, we use this script only for moving furniture based relatively to the player sprite. If a need arises for moving between different layers, please consider making _foreground_ and _background_ layer public properties.