From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns all entities within the specific [Eden Editor layer](Eden_Editor__Layer "Eden Editor: Layer") and its sub-layers.
    To be used when the scenario is running, not in the editor workspace.
    Useful to disable/enable whole parts of the scenario if layers are used during mission design.

    ⓘ

    Default layers are not returned.

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")[Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   getMissionLayerEntities layerName

Parameters:
:   layerName: can be one of:

    * [String](String "String") - case-insensitive; layer name in the editor. If multiple layers with the same name are present in the scenario, the first found one is used
    * [Number](Number "Number") - layer ID in the editor

Return Value:
:   [Array](Array "Array") with [objects, markers, [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") groups] (or empty array if the layer does not exist)

### Examples

Example 1:
:   <private> _base [=](a___b) getMissionLayerEntities "Base";

Example 2:
:   delete all objects within that layer after the player is over 800m away from _someObject:

    <waitUntil> { <sleep> 1; (<player> <distance> _someObject) [>](a_greater_b) 800 };
    <private> _simpleObjects [=](a___b) (getMissionLayerEntities "Simple Objects") <select> 0;
    {
    <deleteVehicle> [_x](Magic_Variables#x);
    } <forEach> _simpleObjects;

Example 3:
:   <private> _layer1337Entities [=](a___b) getMissionLayerEntities 1337;

Example 4:
:   getMissionLayerEntities 42 <params> [["_objects", []], ["_markers", []], ["_groups", []]];

### Additional Information

See also:
:   [get3DENLayerEntities](get3DENLayerEntities "get3DENLayerEntities")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getMissionLayerEntities&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Oct 26, 2016 - 15:27 (UTC)
:   After an [object](object "object") was deleted from a layer, getMissionLayerEntities will return <NULL-object> for the deleted [object](object "object").

Retrieved from "<https://community.bistudio.com/wiki?title=getMissionLayerEntities&oldid=377616>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")