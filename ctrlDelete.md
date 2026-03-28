From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

Hover & click on the images for description

### Description

Description:
:   Deletes given control. The control has to be created either by script with [ctrlCreate](ctrlCreate "ctrlCreate") or to have deletable property in config set to 1. Use [ctrlShow](ctrlShow "ctrlShow") [false](false "false") and [ctrlEnable](ctrlEnable "ctrlEnable") [false](false "false") to disable controls that cannot be deleted. Returns [Boolean](Boolean "Boolean") indicating whether the deletion was successful.

    ⚠

    Using ctrlDelete in a [UI eventhandler](User_Interface_Event_Handlers "User Interface Event Handlers") called by the to be deleted control will crash the game! This also happens when a controls group is deleted that contains the "calling" control.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   ctrlDelete control

Parameters:
:   control: [Control](Control "Control")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   ctrlDelete ((<findDisplay> 20000) <displayCtrl> 20001);

### Additional Information

See also:
:   [ctrlCreate](ctrlCreate "ctrlCreate") [ctrlModel](ctrlModel "ctrlModel") [ctrlSetModel](ctrlSetModel "ctrlSetModel") [ctrlPosition](ctrlPosition "ctrlPosition") [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") [ctrlClassName](ctrlClassName "ctrlClassName") [displayCtrl](displayCtrl "displayCtrl") [ctrlModelScale](ctrlModelScale "ctrlModelScale") [ctrlSetModelScale](ctrlSetModelScale "ctrlSetModelScale") [ctrlModelDirAndUp](ctrlModelDirAndUp "ctrlModelDirAndUp") [ctrlSetModelDirAndUp](ctrlSetModelDirAndUp "ctrlSetModelDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlDelete&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlDelete&oldid=337526>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")