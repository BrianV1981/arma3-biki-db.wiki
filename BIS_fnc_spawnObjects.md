From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Create a stack of objects at given position or on top of given object (eg. table).

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [position, className, count, offsetMatrix, offsetDir, dirNoise, enableSimulation] call BIS_fnc_spawnObjects

Parameters:
:   position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position"), or [Array](Array "Array") as [referenceObject, placement]

    * referenceObject: [Object](Object "Object")
    * placement: [String](String "String") - can be:
      + "BOTTOM" = at the bottom of the object
      + "TOP" = top of the objects boundingbox
      + "GROUND" = sitting just on the ground
      + "ROADWAY" = sitting just on the ground
:   className: [String](String "String") - class of the object(s) to spawn; all will use the same class
:   count: [Number](Number "Number") - (Optional, default: 1) how many objects will be spawned
:   offsetMatrix: [Array](Array "Array") - (Optional, default: [0, 0, 0]) starting spawning position offset
:   offsetDir: [Number](Number "Number") - (Optional, default: 0) starting spawning direction offset
:   dirNoise: [Code](Code "Code") - (Optional, default: { 0 }) spawned object direction delta from the starting direction, defined as code returning dir delta value
:   enableSimulation: [Boolean](Boolean "Boolean") - (Optional, default: false) shall the simulation of the spawned objects be enabled or not

Return Value:
:   [Array](Array "Array") of created [Objects](Object "Object")

### Examples

Example 1:
:   <private> _randomPos [=](a___b) [(<random> 0.2) -0.1, (<random> 0.2) -0.1, 0];
    _objects [=](a___b) [[_table, "TOP"], "Box_NATO_Wps_F", 3, _randomPos, (<random> 20) <-> 10] <call> BIS_fnc_spawnObjects;

### Additional Information

See also:
:   [createVehicle](createVehicle "createVehicle") [createSimpleObject](createSimpleObject "createSimpleObject") [enableSimulation](enableSimulation "enableSimulation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_spawnObjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_spawnObjects&oldid=378126>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")