From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Move given unit to given respawn position. Units moved to height >= 30m will start on parachute. Position [0,0,0] is blacklisted. This function must be executed where unit to be moved is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").

Execution:
:   [call](call "call")

Groups:
:   [Respawn](offline_stub "Category:Function Group: Respawn")

### Syntax

Syntax:
:   [unit, position, canBeDead] call BIS_fnc_moveToRespawnPosition

Parameters:
:   unit: [Object](Object "Object") - unit to move
:   position: [Object](Object "Object"), [Group](Group "Group"), [String](String "String") or [Array](Array "Array")

    * [Object](Object "Object") or [Group](Group "Group") - Object or Group to move unit to. Move to the object position or inside an object if the object is a vehicle, or if group or unit is in vehicle and there is an empty seat
    * [String](String "String") - Marker to move unit to. Marker size will be used for random placement area and marker direction for unit direction
    * [Array](Array "Array") - Precise [PositionAGL](Position#PositionAGL "Position") to move unit to. [x,y] array will be converted to [x,y,0]
:   canBeDead: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) whether or not dead are allowed:

    * [true](true "true") - moved unit and/or object to which unit is moved can be dead
    * [false](false "false") - both moved unit and vehicle or unit at position (if any) must be alive

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true"): move succeeded, [false](false "false"): move failed

### Examples

Example 1:
:   [<player>, "SpawnMarker1"] <call> BIS_fnc_moveToRespawnPosition;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_moveToRespawnPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_moveToRespawnPosition&oldid=328433>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Respawn](offline_stub "Category:Function Group: Respawn")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")