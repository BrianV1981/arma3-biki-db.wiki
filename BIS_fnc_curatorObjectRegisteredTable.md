From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Register curator object costs from a table.  
    A table can be exported into a spreadsheet using [BIS_fnc_exportCuratorCostTable](BIS_fnc_exportCuratorCostTable "BIS fnc exportCuratorCostTable") and used as argument for this function.

Execution:
:   [call](call "call")

Multiplayer:
:   Must be executed where the logic is local (on the machine of the player it is assigned to)

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

### Syntax

Syntax:
:   [curatorLogic, [className, cost, className, cost...]] call BIS_fnc_curatorObjectRegisteredTable

Parameters:
:   curatorLogic: [Object](Object "Object") - the curator logic to set the object costs for.
:   className: [String](String "String") - the class name of the object you wish to assign a cost to. Any objects not listed in the array won't appear in the curator's unit list.
:   cost: [Number](Number "Number") - the cost you wish to assign to the preceding object. The cost should be between 0 and 1, with 1 representing the entire resource bar of the curator.

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   // Nothing but the listed flare modules will show up in the curator's unit list
    [<getAssignedCuratorLogic> <player>, ["ModuleFlareWhite_F",0.02,"ModuleFlareYellow_F",0.02,"ModuleFlareGreen_F",0.02]] <call> BIS_fnc_curatorObjectRegisteredTable;

### Additional Information

See also:
:   [BIS_fnc_exportCuratorCostTable](BIS_fnc_exportCuratorCostTable "BIS fnc exportCuratorCostTable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_curatorObjectRegisteredTable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-11-10 - 17:02 (UTC)

[SilentSpike](offline_stub "User:SilentSpike")
:   Be aware that you must provide an equal number of elements to the array of class names and costs.
    That mean every class name should be followed by an associated cost.
    You can add as many objects as you want as long as this condition is met.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_curatorObjectRegisteredTable&oldid=349171>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")