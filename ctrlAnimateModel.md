From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.84") [1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")

Hover & click on the images for description

### Description

Description:
:   Process an animation of 3D [Arma: GUI Configuration](Arma__GUI_Configuration "Arma: GUI Configuration"). Command uses name defined by source property and works similar like [animateSource](animateSource "animateSource") command.

Groups:
:   [GUI Control - Object](offline_stub "Category:Command Group: GUI Control - Object")

### Syntax

Syntax:
:   control ctrlAnimateModel [source, phase, speed]

Parameters:
:   control : [Control](Control "Control") - 3D control
:   source: [String](String "String") - common source
:   phase: [Number](Number "Number") - wanted animation phase
:   speed: [Boolean](Boolean "Boolean") or [Number](Number "Number") - (Optional, default [false](false "false"))

    * [Boolean](Boolean "Boolean") - when set to [true](true "true"), animation is instant
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") [Number](Number "Number") - > 0 is treated as config speed value multiplier

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control3D ctrlAnimateModel ["Close", 1];

Example 2:
:   _ctrlLaptop ctrlAnimateModel ["Lid", 1, 2];

### Additional Information

See also:
:   [ctrlAnimationPhaseModel](ctrlAnimationPhaseModel "ctrlAnimationPhaseModel") [ctrlCreate](ctrlCreate "ctrlCreate") [ctrlDelete](ctrlDelete "ctrlDelete") [ctrlModel](ctrlModel "ctrlModel") [ctrlPosition](ctrlPosition "ctrlPosition") [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") [ctrlClassName](ctrlClassName "ctrlClassName") [displayCtrl](displayCtrl "displayCtrl") [ctrlModelScale](ctrlModelScale "ctrlModelScale") [ctrlSetModelScale](ctrlSetModelScale "ctrlSetModelScale") [ctrlModelDirAndUp](ctrlModelDirAndUp "ctrlModelDirAndUp") [ctrlSetModelDirAndUp](ctrlSetModelDirAndUp "ctrlSetModelDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlAnimateModel&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlAnimateModel&oldid=329860>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Object](offline_stub "Category:Command Group: GUI Control - Object")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")