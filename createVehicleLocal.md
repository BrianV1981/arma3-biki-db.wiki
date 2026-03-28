From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates an object of the given type. The Created object is not transferred through network in MP games.
    [netId](netId "netId") of such vehicle in multiplayer will be "0:0". To disable local vehicle creation, use [CfgDisabledCommands](CfgDisabledCommands "CfgDisabledCommands") to blacklist this command.
    Alternatively, you can use [createSimpleObject](createSimpleObject "createSimpleObject") with local option enabled where applicable.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   type createVehicleLocal position

Parameters:
:   type: [String](String "String") - vehicle/object className
:   position: [PositionAGL](Position#PositionAGL "Position")

Return Value:
:   [Object](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   createVehicleLocal [type, position, markers, placement, special]

Parameters:
:   type: [String](String "String") - vehicle/object className
:   position: [Object](Object "Object"), [Position2D](Position#Introduction "Position") or [PositionATL](PositionATL "PositionATL") ([PositionAGL](PositionAGL "PositionAGL") if watercraft or amphibious) - desired placement position
:   markers: [Array](Array "Array") of [Strings](String "String") - (Optional, default []) if the markers array contains any markers, the position is randomly picked from array of given markers plus desired placement position.
    If any of the markers were given z coordinate with [setMarkerPos](setMarkerPos "setMarkerPos"), the vehicle will also be created at given z coordinate.
:   placement: [Number](Number "Number") - (Optional, default 0) the vehicle is placed inside a circle with given position as center and placement as its radius.
:   special: [String](String "String") - (Optional, default "NONE") can be one of the following:

    * "NONE" - will look for suitable empty position near given position (subject to other placement params) before placing vehicle there.
    * "CAN_COLLIDE" - places vehicle at given position (subject to other placement params), without checking if others objects can cross its 3D model.
    * "FLY" - if vehicle is capable of flying and has crew, it will be made airborne at default height.

    If *special* is "" or not specified, default "NONE" is used.

Return Value:
:   [Object](Object "Object") - created vehicle or [objNull](objNull "objNull") if failed

### Examples

Example 1:
:   _lightSource [=](a___b) "#lightpoint" createVehicleLocal _pos;

Example 2:
:   Multiple types:

    <private> _lightSource [=](a___b) "#lightsource" createVehicleLocal _pos; // see [Light Source Tutorial](Light_Source_Tutorial "Light Source Tutorial")
    <private> _lightReflector [=](a___b) "#lightreflector" createVehicleLocal _pos; // see [Light Source Tutorial](Light_Source_Tutorial "Light Source Tutorial") - since Arma 3 v2.06
    <private> _particleSource [=](a___b) "#particlesource" createVehicleLocal _pos; // see [Particles Tutorial](Particles_Tutorial "Particles Tutorial")
    <private> _dynamicSound [=](a___b) "#dynamicsound" createVehicleLocal _pos; // see [createSoundSource](createSoundSource "createSoundSource")

Example 3:
:   // since Arma 3 v2.14
    <private> _lightPoint [=](a___b) createVehicleLocal ["#lightpoint", <getMarkerPos> "marker1", ["marker2", "marker3"], 0, "NONE"];

### Additional Information

See also:
:   [createVehicle](createVehicle "createVehicle") [createMine](createMine "createMine") [deleteVehicle](deleteVehicle "deleteVehicle") [createUnit](createUnit "createUnit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createVehicleLocal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Jun 05, 2008 - 07:18 (UTC)
:   If the object that is created is of the type ammo, then it will created on **all** clients (*tested only on VBS2*).

[DamonDaemon](offline_stub "User:DamonDaemon") - [c](offline_stub "Special:Contributions/DamonDaemon")
:   Posted on Sep 05, 2013 - 18:04 (UTC)
:   Indeed the type of Ammo is transfered to **ALL** clients, but apparently also the muzzle effects (firing sound, light, etc.); this includes muzzles from Horns (Truck or Car Horn, Bicycle bells, etc.) as well as any other weapon. Tested on ArmA - Arma 2:OA (latest patch).

[demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/demellion")
:   Posted on Nov 02, 2018 - 12:16 (UTC)
:   **WARNING:** Do not instigate [createVehicle](createVehicle "createVehicle") or createVehicleLocal within a server function executed with [preInit](Arma_3__Functions_Library#Pre_and_Post_Init "Arma 3: Functions Library") flag.  
    This will cause *"You cannot play/edit this mission"* for a vehicles compiled from a [-mod](Arma_3__Startup_Parameters#Modifications "Arma 3: Startup Parameters") and make server skip/loop that mission init.

Retrieved from "<https://community.bistudio.com/wiki?title=createVehicleLocal&oldid=377538>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")