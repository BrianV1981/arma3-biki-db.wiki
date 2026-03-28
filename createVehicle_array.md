From Bohemia Interactive Community

(Redirected from [createVehicle array](index "createVehicle array"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.34") [1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates an empty object of given classname type.
    See [Arma 3: Assets](Arma_3__Assets "Arma 3: Assets") / [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles"), or [Category:CfgVehicles](offline_stub "Category:CfgVehicles") for earlier games.

    ⓘ

    * To create objects of type "Logic", use [createUnit](createUnit "createUnit").
    * To create an editable  [Eden Editor](offline_stub "Category:Eden Editor") entity, see [create3DENEntity](create3DENEntity "create3DENEntity").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    To avoid vehicle randomisation in Arma 3, set the BIS_enableRandomization variable immediately after creating the vehicle:

    <private> "_vehicle";
    <isNil> { // run [unscheduled](Scheduler#Unscheduled_Environment "Scheduler")
    _vehicle [=](a___b) "C_Offroad_01_F" createVehicle <getPosATL> <player>;
    _vehicle <setVariable> ["BIS_enableRandomization", <false>];
    };
    // the _vehicle variable is available after that

    See the [Arma 3: Vehicle Customisation](Arma_3__Vehicle_Customisation "Arma 3: Vehicle Customisation") page for more information and settings.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   type createVehicle position

Parameters:
:   type: [String](String "String") - vehicle/object className
:   position: [Position](Position "Position") - desired placement position. If the exact position is occupied, nearest empty position is used.

Return Value:
:   [Object](Object "Object")

### Alternative Syntax

Syntax:
:   createVehicle [type, position, markers, placement, special]

Parameters:
:   type: [String](String "String") - vehicle/object className
:   position: [Object](Object "Object"), [Position2D](Position#Introduction "Position"), [PositionATL](PositionATL "PositionATL") or [PositionAGL](PositionAGL "PositionAGL") - desired placement position, ([PositionAGL](PositionAGL "PositionAGL") if watercraft or amphibious)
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
:   _jeep [=](a___b) "Jeep" createVehicle <position> <player>;

Example 2:
:   _heli [=](a___b) "AH1Z" createVehicle <getMarkerPos> "hspawn";

Example 3:
:   _veh [=](a___b) createVehicle ["ah1w", <position> <player>, [], 0, "FLY"];

Example 4:
:   _veh [=](a___b) createVehicle ["2S6M_Tunguska", <getMarkerPos> "marker1", ["marker2", "marker3"], 0, "NONE"];

Example 5:
:   Objects such as

    * "test_EmptyObjectForBubbles"
    * "test_EmptyObjectForFireBig"
    * "test_EmptyObjectForSmoke"

    create additional emitters, which are stored in "effects" variable on the object. Since Arma 3 v1.72 these emitters are automatically deleted when object is deleted

    0 <spawn>
    {
    <private> _fire [=](a___b) "test_EmptyObjectForFireBig" createVehicle <position> <player>;
    <sleep> 5;
    <deleteVehicle> _fire;
    };

Example 6:
:   The following explosives (ending with _Scripted) can be set off by applying [setDamage](setDamage "setDamage") 1 to them for ease of scripting:

    * "DemoCharge_Remote_Ammo_Scripted"
    * "SatchelCharge_Remote_Ammo_Scripted"
    * "ClaymoreDirectionalMine_Remote_Ammo_Scripted"

    _claymore [=](a___b) "ClaymoreDirectionalMine_Remote_Ammo_Scripted" createVehicle <position> <player>;
    _claymore <spawn>
    {
    <sleep> 5;
    [_this](Magic_Variables#this) <setDamage> 1;
    };

Example 7:
:   Add inventory to objects without inventory:

    _boxes [=](a___b) "Land_Pallet_MilBoxes_F" createVehicle <position> <player>;
    _cargo [=](a___b) "Supply500" createVehicle [0,0,0];
    _cargo <attachTo> [_boxes, [0,0,0.85]];
    // optional for objects that can take damage
    _boxes <addEventHandler> ["Killed",
    {
    {
    <detach> [_x](Magic_Variables#x);
    <deleteVehicle> [_x](Magic_Variables#x);
    }
    <forEach> <attachedObjects> ([_this](Magic_Variables#this) <select> 0);
    }];

Example 8:
:   Drop player's weapon:

    _weaponHolder [=](a___b) "GroundWeaponHolder_Scripted" createVehicle <position> <player>;
    <player> <action> ["DropWeapon", _weaponHolder, <currentWeapon> <player>];

Example 9:
:   The following weapon holders (ending with *_Scripted*) do **not** auto-delete when empty. It is up to the mission maker to take care of these:

    * "GroundWeaponHolder_Scripted"
    * "WeaponHolderSimulated_Scripted"
    * "Weapon_Empty" (a special weaponholder that displays only a single weapon, even if it contains magazines for this weapon)

    0 <spawn>
    {
    <private> _weaponHolder [=](a___b) createVehicle ["Weapon_Empty", <getPosATL> <player>, [], 0, "CAN_COLLIDE"];
    _weaponHolder <addWeaponCargo> ["arifle_Katiba_F", 1];
    <hint> "You have 5 seconds to grab this weapon";
    <sleep> 5;
    <deleteVehicle> _weaponHolder;
    };

### Additional Information

See also:
:   [createVehicleLocal](createVehicleLocal "createVehicleLocal") [create3DENEntity](create3DENEntity "create3DENEntity") [createVehicleCrew](createVehicleCrew "createVehicleCrew") [createAgent](createAgent "createAgent") [createTrigger](createTrigger "createTrigger") [createUnit](createUnit "createUnit") [createMine](createMine "createMine") [deleteVehicle](deleteVehicle "deleteVehicle") [createGroup](createGroup "createGroup") [createCenter](createCenter "createCenter") [setVehiclePosition](setVehiclePosition "setVehiclePosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createVehicle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[MrSanchez](offline_stub "User:MrSanchez (page does not exist)") - [c](offline_stub "Special:Contributions/MrSanchez")
:   Posted on Aug 22, 2015 - 13:04 (UTC)
:   GroundWeaponHolder class is automatically deleted when empty after 0.5 to 1 seconds in A3 1.48. The exact delay is random but never lower than 0.50 secs after creation.
    You can stop deletion by adding something (cargo) to it within 0.5 seconds.

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on May 16, 2017 - 09:05 (UTC)
:   For the alternative syntax, if the vehicle has `canFloat = 1;` in its config class (e.g. boats and wheeled APCs) the command expects [PositionAGL](Position#PositionAGL "Position"),
    otherwise always [PositionATL](Position#PositionATL "Position").

[demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/demellion")
:   Posted on Nov 02, 2018 - 12:16 (UTC)
:   **WARNING:** Do not instigate createVehicle or [createVehicleLocal](createVehicleLocal "createVehicleLocal") within a server function executed with [preInit](Arma_3__Functions_Library#Pre_and_Post_Init "Arma 3: Functions Library") flag.  
    This will cause *"You cannot play/edit this mission"* for a vehicles compiled from a [-mod](Arma_3__Startup_Parameters#Modifications "Arma 3: Startup Parameters") and make server skip/loop that mission init.

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Aug 10, 2019 - 09:10 (UTC)
:   The main syntax creates vehicles at ground level ignoring the Z in *pos* and is also faster than the alternative syntax.

    "vehclass" createVehicle pos;

    This is equivalent to

    createVehicle ["vehclass", [pos <select> 0, pos <select> 1, 0], [], 0, "NONE"];

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Mar 13, 2022 - 17:22 (UTC)
:   Objects are created with a [vectorUp](vectorUp "vectorUp") of [terrain surface normal](surfaceNormal "surfaceNormal"). If you are creating new buildings to add to the map, you will probably want to call [setVectorUp](setVectorUp "setVectorUp") on the newly-spawned object.

    _veh [=](a___b) createVehicle [/*etc...*/];
    _veh <setVectorUp> [0,0,1];

Retrieved from "<https://community.bistudio.com/wiki?title=createVehicle&oldid=377509>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.34](offline_stub "Category:Introduced with Operation Flashpoint version 1.34")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")