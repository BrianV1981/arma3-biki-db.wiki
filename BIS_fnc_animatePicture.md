From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Translates (relative or absolute), scales (relative or absolute), and sets the alpha over time on the provided control.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [control, durationOrSpeed, [translationPosition, isRelativeTranslation, useDuration], [scalePosition, isRelativeScale, scalePivot], alpha] call BIS_fnc_animatePicture

Parameters:
:   control: [Control](Control "Control") - the control to be moved
:   durationOrSpeed: [Number](Number "Number") - (Optional, default 2) transition duration *or* movement speed, depending on *useDuration*
:   translationPosition: [Array](Array "Array") format [Position2D](Position#Position2D "Position") - (Optional, default [0,0])
:   isRelativeTranslation - [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) is *translationPosition* relative to the original *control*'s position
:   useDuration: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if set to [false](false "false"), *durationOrSpeed* will be used as *control* speed (and effect duration will be recalculated from it)
:   scalePosition: [Number](Number "Number") or [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default 1) define X and Y scale value
:   isRelativeScale: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) is *scalePosition* relative to the original *control*'s scale
:   scalePivot: [String](String "String") - (Optional, default "center") case-**in**sensitive. Possible values:

    * "topLeft"
    * "topCenter"
    * "topRight"
    * "centerLeft"
    * "center" - fallback value
    * "centerRight"
    * "bottomLeft"
    * "bottomCenter"
    * "bottomRight"
:   alpha: [Number](Number "Number") - (Optional, default 0) *control*'s final opacity

Return Value:
:   [Number](Number "Number") - animation's duration

### Examples

Example 1:
:   <private> _t [=](a___b)
    [
    _controlFront,
    1,
    [[0.5, 0.5], <true>, <false>],
    [],
    0.5
    ]
    <call> BIS_fnc_animatePicture;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_animatePicture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_animatePicture&oldid=336173>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")