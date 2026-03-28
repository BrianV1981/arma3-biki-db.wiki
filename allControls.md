From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.38") [1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")

Hover & click on the images for description

### Description

Description:
:   Returns a list of all controls in the provided display or controls group, including "sub"-controls from other [CT_CONTROLS_GROUPs](CT_CONTROLS_GROUP "CT CONTROLS GROUP").

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   allControls display

Parameters:
:   display: [Display](Display "Display")

Return Value:
:   [Array](Array "Array") of [Controls](Control "Control")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### Alternative Syntax

Syntax:
:   allControls controlsGroup

Parameters:
:   controlsGroup: [Control](Control "Control") - [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP")

Return Value:
:   [Array](Array "Array") of [Controls](Control "Control")

### Examples

Example 1:
:   _allCtrls [=](a___b) allControls <findDisplay> 46;

Example 2:
:   _allSubCtrls [=](a___b) allControls _myControlsGroup;

### Additional Information

See also:
:   [allDisplays](allDisplays "allDisplays") [controlsGroupCtrl](controlsGroupCtrl "controlsGroupCtrl") [ctrlCreate](ctrlCreate "ctrlCreate") [allVariables](allVariables "allVariables") [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [allDeadMen](allDeadMen "allDeadMen")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allControls&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allControls&oldid=352271>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")