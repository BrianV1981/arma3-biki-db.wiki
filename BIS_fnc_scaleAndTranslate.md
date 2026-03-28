From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Translates, scales (with pivot) and fades a picture control over time.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [picture, scaleFactor, pivot, translation, durationOrSpeed, isDuration, fade] call BIS_fnc_scaleAndTranslate

Parameters:
:   picture: [Control](Control "Control") - picture that has to be modified
:   scaleFactor: [Number](Number "Number") - (Optional, default 1) how much the picture has to be scaled (> 1 makes it bigger, 1 keeps it the same, < 1 makes it smaller)
:   pivot: [String](String "String") - (Optional, default "center") select the pivot's position (i.e. center of the scaling process); can be one of:

    * "topLeft"
    * "topCenter"
    * "topRight"
    * "centerLeft"
    * "center"
    * "centerRight"
    * "bottomLeft"
    * "bottomCenter"
    * "bottomRight"
:   translation: [Array](Array "Array") format [x, y] - (Optional, default [0, 0]) how much the picture has to be moved
:   durationOrSpeed: [Number](Number "Number") - (Optional, default 2) either the duration of the animation(default) or the speed of the translation, depending on what the next parameter is set to
:   isDuration: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if [true](true "true"), *durationOrSpeed* is considered duration; if [false](false "false") it is considered speed
:   fade: [Number](Number "Number") - (Optional, default 0) transparency of the image at the end of the animation (in range 0..1: 0 = visible, 1 = invisible)

Return Value:
:   [Number](Number "Number") - duration of the animation; useful for determining how much sleep time is needed between animations

### Examples

Example 1:
:   [_controlFront, 0.8, "topLeft"] <call> BIS_fnc_scaleAndTranslate;
    <private> _t [=](a___b) [_controlFront, 1, "bottomRight", [0.1, 0.1], 0.5, <false>] <call> BIS_fnc_scaleAndTranslate;
    <sleep> (_t [*](a___b) 2);
    [_controlFront, 0.8, "topRight", [0.5, 0.3]] <call> BIS_fnc_scaleAndTranslate;

### Additional Information

See also:
:   [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") [ctrlSetFade](ctrlSetFade "ctrlSetFade") [ctrlCommit](ctrlCommit "ctrlCommit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_scaleAndTranslate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_scaleAndTranslate&oldid=364739>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")