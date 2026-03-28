From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Add an icon displayed in curator interface.

Execution:
:   [call](call "call")

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

### Syntax

Syntax:
:   [object, iconParams, map, 3D] call BIS_fnc_addCuratorIcon

Parameters:
:   object: [Object](Object "Object") - curator module
:   iconParams: [Array](Array "Array") - icon params (see [drawIcon3D](drawIcon3D "drawIcon3D") scripting command for its format)
:   map: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to show icon on map
:   3D: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to show icon in 3D scene

Return Value:
:   [Number](Number "Number") - icon ID, used in [BIS_fnc_removeCuratorIcon](BIS_fnc_removeCuratorIcon "BIS fnc removeCuratorIcon")

### Examples

Example 1:
:   [curatorModule, ["targetIcon.paa", [1,1,1,1], <position> <player>, 1, 1, 45, "Target", 1, 0.05, "TahomaB"], <false>] <call> BIS_fnc_addCuratorIcon;

### Additional Information

See also:
:   [Arma 3: Curator](Arma_3__Curator "Arma 3: Curator") [BIS_fnc_removeCuratorIcon](BIS_fnc_removeCuratorIcon "BIS fnc removeCuratorIcon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addCuratorIcon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addCuratorIcon&oldid=349435>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")