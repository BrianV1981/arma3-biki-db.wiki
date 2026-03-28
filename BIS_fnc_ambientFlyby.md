From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Spawns an air unit that moves from point A to point B, never engaging nor being engaged. It is set as captive and will despawn once it reaches its destination.

    ⓘ

    Created vehicle is [set captive](setCaptive "setCaptive"), making its side [civilian](civilian "civilian").

Execution:
:   [call](call "call")

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   [startPos, endPos, altitude, speedMode, classname, side] call BIS_fnc_ambientFlyby

Parameters:
:   startPos: [Position](Position "Position") - start position of the air unit. The Z value does not matter and is replaced by *altitude*
:   endPos: [Array](Array "Array") format [PositionAGL](Position#PositionAGL "Position") - end position where the air unit moves to and despawns (through [addWaypoint](addWaypoint "addWaypoint"))
:   altitude: [Number](Number "Number") - (Optional, default 100) height at which air unit will spawn and fly above ground level
:   speedMode: [String](String "String") - (Optional, default "NORMAL") [speed mode](speedMode "speedMode") at which air unit travels. Possible values are "LIMITED", "NORMAL" and "FULL"
:   classname: [String](String "String") - (Optional, default "B_Heli_Light_01_F") vehicle classname defined in [CfgVehicles](CfgVehicles "CfgVehicles")
:   side: [Side](Side "Side") - (Optional, default [west](west "west")) side to which the vehicle belongs

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if function executed successfully.

### Examples

Example 1:
:   // spawns a Littlebird that flies from position 200,200,50 to 250,250,75 at altitude 100 and normal speed
    [[200,200,50], [250,250,75]] <call> BIS_fnc_ambientFlyby;

Example 2:
:   [<getPosATL> <player>, <getPosATL> opforUnit, 400, "FULL", "B_Heli_Light_01_Armed_F", <west>] <call> BIS_fnc_ambientFlyby;

### Additional Information

See also:
:   [createVehicle](createVehicle "createVehicle") [BIS_fnc_spawnVehicle](BIS_fnc_spawnVehicle "BIS fnc spawnVehicle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ambientFlyby&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ambientFlyby&oldid=364496>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")