From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Creates non-simulated framerate and network performance friendly object - a [Simple Object](Arma_3__Simple_Objects "Arma 3: Simple Objects") - and applies different adjustments to fake non-existing physX and engine interactions. The adjustments need either to be stored in the object config or provided as the function input, otherwise they need to be done manually.  
      
    Simple objects cannot be destroyed and do not interact with the environment. They are useful for creating low performance-demanding static compositions (walls, rocks, wrecks, …) and/or environments where shooting and collisions are not expected.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [input, position, direction, followTerrain, forceSuperSimpleObject, local] call BIS_fnc_createSimpleObject

Parameters:
:   input: [String](String "String") or [Array](Array "Array"):

    * [String](String "String"): classname of the object to be created. This is the preferred way if the asset config definition contains the adjustment data or the data are not needed (most objects do not need adjustments).
    * [Array](Array "Array"): adjustment data in format [class, model, reversed, verticalOffset, animationAdjustments, selectionsToHide]:
      + class: [String](String "String") - (Optional, default "") asset CfgVehicles config class (**at least either *model* or *class* must be provided, ideally both**)
      + model: [String](String "String") - (Optional, default "") Path to the vehicle p3d model; needs to start without backslash and must end with the proper file extension ".p3d"
      + reversed: [Number](Number "Number") - (Optional, default 0) some objects, usually vehicles, are reversed in p3d; valid values are:
        - 1: reverse
        - 0: no change - any value other than 1 will result in no change
      + verticalOffset: [Number](Number "Number") - (Optional, default 0) fix for non-existant physX; usually needed only for vehicles
      + animationAdjustments: [Array](Array "Array") - (Optional, default []) animation that need to be animated to given state, in format [animationName, animationState]:
        - animationName: [String](String "String") - animation name
        - animationState: [Number](Number "Number") - animation state
      + selectionsToHide: [Array](Array "Array") - (Optional, default []) all listed selections will be hidden
:   position: [Array](Array "Array") format [PositionASL](Position#PositionASL "Position") - the object will be placed by the **model centre**'s position (see [getPosWorld](getPosWorld "getPosWorld"))
:   direction: [Number](Number "Number") - (Optional, default 0)
:   followTerrain: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to follow terrain inclination, [false](false "false") to be horizontally aligned
:   forceSuperSimpleObject: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to create a **Super Simple Object** from p3d path (that **must** be provided)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   local: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to create [local](local "local") instance of the object

Return Value:
:   [Object](Object "Object") - the created Simple Object, [objNull](objNull "objNull") if creation failed

### Examples

Example 1:
:   ["B_Boat_Armed_01_minigun_F", <getPosWorld> <player>, <getDir> <player>] <call> BIS_fnc_createSimpleObject;

Example 2:
:   ["B_Boat_Armed_01_minigun_F", <player> <modelToWorldWorld> [0,5,0], <getDir> <player> [+](_) 90, <false>, <false>] <call> BIS_fnc_createSimpleObject;

### Additional Information

See also:
:   [Arma 3: Simple Objects](Arma_3__Simple_Objects "Arma 3: Simple Objects") [createSimpleObject](createSimpleObject "createSimpleObject") [BIS_fnc_adjustSimpleObject](BIS_fnc_adjustSimpleObject "BIS fnc adjustSimpleObject") [BIS_fnc_replaceWithSimpleObject](BIS_fnc_replaceWithSimpleObject "BIS fnc replaceWithSimpleObject") [BIS_fnc_simpleObjectData](BIS_fnc_simpleObjectData "BIS fnc simpleObjectData") [getPosWorld](getPosWorld "getPosWorld") [setPosWorld](setPosWorld "setPosWorld")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_createSimpleObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_createSimpleObject&oldid=352418>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")