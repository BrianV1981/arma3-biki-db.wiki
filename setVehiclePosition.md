From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves the object to a given position (same as [createVehicle](createVehicle "createVehicle") placement algorithm). Uses either the position that's defined by the *position* param, or one of the marker positions from the markers array. The object is placed inside a circle with *position* as its center and *placement* as its radius. The type of placement could also be controlled with *special*.  
      
    If position is in water and the vehicle can float, it is placed on water surface, otherwise it is placed on the ground, even if the ground is under water. If roof surfaces support walking, units will be placed on roofs if such position is given.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")[Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setVehiclePosition [position, markers, placement, special]

Parameters:
:   object: [Object](Object "Object")
:   position: [PositionATL](Position#PositionATL "Position") ([PositionAGL](Position#PositionAGL "Position") if boat or amphibious), [Position2D](Position#Introduction "Position"), or [Object](Object "Object") - desired placement position.
    If object is given, object position is used for *position*. Normally only *x* and *y* are considered, unless "CAN_COLLIDE" is used for special placement
:   markers: [Array](Array "Array") of [Strings](String "String") - if the markers array contains one or more marker names, the position is chosen randomly and could be one of the marker positions or just the supplied main position.
    If marker had z coordinate set with [setMarkerPos](setMarkerPos "setMarkerPos"), the vehicle will be placed on the nearest surface below this z coordinate
:   placement: [Number](Number "Number") - the vehicle is randomly placed inside a circle with given position as center and placement as its radius
:   special: [String](String "String") - (Optional, default "NONE") can be one of the following:

    * "NONE" - will look for suitable empty position near given position (subject to other placement params) before placing vehicle there.
    * "CAN_COLLIDE" - places vehicle at given position (subject to other placement params), without checking if others objects can cross its 3D model.
    * "FLY" - if vehicle is capable of flying and has crew, it will be made airborne at default height.

    If *special* is "" or not specified, default "NONE" is used.

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success, [false](false "false") on failure

### Examples

Example 1:
:   // place the player at either [1000,2000], or one of the three markers positions
    <player> setVehiclePosition [[1000,2000], ["Pos1","Pos2","Pos3"], 0, "CAN_COLLIDE"];

Example 2:
:   heli setVehiclePosition [<player>, [], 0, "FLY"];

Example 3:
:   _cam [=](a___b) "camera" <camCreate> [0,0,0];
    _cam <setDir> <random> 360;
    _cam setVehiclePosition [[5000,5000], [], 1000, "NONE"];
    _cam <setPosWorld> (<getPosWorld> _cam <vectorAdd> [0,0,1.8]);
    _cam <cameraEffect> ["Internal", "Back"];

Example 4:
:   <private> _tablePos [=](a___b) <player> <getRelPos> [3, 0];
    <private> _table [=](a___b) "Land_CampingTable_F" <createVehicle> [0,0,0];
    <private> _laptop [=](a___b) "Land_Laptop_unfolded_F" <createVehicle> [0,0,0];
    _table <setPos> _tablePos;
    _laptop setVehiclePosition [_tablePos <vectorAdd> [0.5, 0.2, 10], [], 0, "CAN_COLLIDE"];
    _laptop <attachTo> [_table];

### Additional Information

See also:
:   [setPos](setPos "setPos") [createUnit](createUnit "createUnit") [setPosASL](setPosASL "setPosASL") [setPosWorld](setPosWorld "setPosWorld") [setPosWorld](setPosWorld "setPosWorld") [createVehicle](createVehicle "createVehicle") [setPosAGLS](Position#setPosAGLS "Position")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVehiclePosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 24, 2015 - 15:43 (UTC)
:   If you need to set [direction](direction "direction") as well, set it before using setVehiclePosition. The command will use existing dir of the object for its calculations.

    <player> <setDir> <random> 360;
    <player> setVehiclePosition [<player>, [], 100, "none"];

Retrieved from "<https://community.bistudio.com/wiki?title=setVehiclePosition&oldid=377535>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")