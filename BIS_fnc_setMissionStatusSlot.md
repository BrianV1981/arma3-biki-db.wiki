From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

Hover & click on the images for description

### Description

Description:
:   Set a slot for mission status with sectors, respawn tickets, etc.

Execution:
:   [call](call "call")

Groups:
:   [Missions](offline_stub "Category:Function Group: Missions")

### Syntax

Syntax:
:   [id, text, texture, color, fade, position, barHeight] call BIS_fnc_setMissionStatusSlot

Parameters:
:   id: [Number](Number "Number") - slot ID. Use -1 to assign it automatically
:   text: [String](String "String") - text
:   texture: [String](String "String") - icon path
:   color: [Array](Array "Array") - color in RGBA format
:   fade: [Number](Number "Number") - slot fade, 0 is fully visible, 0 hidden
:   position: [Array](Array "Array") in Position format - position top which camera moves after clicking on the slot
:   barHeight: [Number](Number "Number") - slot progress bar height in range <0;1>

Return Value:
:   [Number](Number "Number") - slot ID

### Examples

Examples:
:   *[Example needed](offline_stub "Category:Maintenance/RV/Example needed")*

### Additional Information

See also:
:   [BIS_fnc_showMissionStatus](BIS_fnc_showMissionStatus "BIS fnc showMissionStatus")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setMissionStatusSlot&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setMissionStatusSlot&oldid=349123>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Missions](offline_stub "Category:Function Group: Missions")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")