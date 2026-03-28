From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns an array of all vehicles available to current client. This command returns both empty and crewed vehicles but not soldiers. It will also return "WeaponHolderSimulated" of dead bodies (weapon on the ground). Vehicles created with [createVehicleLocal](createVehicleLocal "createVehicleLocal") will only be returned on the client that created them.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   vehicles

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   _vehicles [=](a___b) vehicles;

### Additional Information

See also:
:   [allGroups](allGroups "allGroups") [allUnits](allUnits "allUnits") [units](units "units") [entities](entities "entities") [agents](agents "agents") [playableUnits](playableUnits "playableUnits") [switchableUnits](switchableUnits "switchableUnits") [allPlayers](allPlayers "allPlayers") [allDead](allDead "allDead") [allDeadMen](allDeadMen "allDeadMen") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allCurators](allCurators "allCurators") [allObjects](allObjects "allObjects") [allMissionObjects](allMissionObjects "allMissionObjects") [allSimpleObjects](allSimpleObjects "allSimpleObjects") [allMines](allMines "allMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=vehicles&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jun 18, 2024 - 06:18 (UTC)
:   This command returns a lot of crap that is not really a vehicle in a common sense - simulated weapon holders, clutter cutters, etc. It also skips "out" vehicles (disassembled drones and statics). Be careful iterating through it as it may be expensive.
    Here is a list of most vehicle simulations that are returned by this command:

    airplanex
    artillerymarker
    car
    carx
    <fire>
    helicopterrtd
    lasertarget
    motorcycle
    nvmarker
    parachute
    paraglide
    rope
    shipx
    submarinex
    suppresstarget
    tankx
    thing
    thingx

    Generated using this code bit:

    <private> _sims [=](a___b) <createHashMap>;
    {
    <private> _sim [=](a___b) <toLowerANSI> <getText>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "simulation");
    <if>[!](__a)(_sim <in> _sims) <then> {
    _sims <set> [_sim, <configName> [_x](Magic_Variables#x)];
    };
    } <forEachReversed> ("getNumber(_x >> 'scope') > 0" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles"));
    <private> _used_sims [=](a___b) [];
    {
    <if>(<createVehicle> [[_y](Magic_Variables#y), [<random> 1e5,<random> 1e5,<random> 1e5], [], 0, "CAN_COLLIDE"] <in> vehicles) <then> {
    _used_sims <pushBack> [_x](Magic_Variables#x);
    };
    } <forEach> _sims;
    _used_sims <sort> <true>;
    <copyToClipboard> (_used_sims <joinString> <toString> [10]);

    There is probably more simulations not listed like non-x versions of vehicle simulations but these are ones actually used in A3.

Retrieved from "<https://community.bistudio.com/wiki?title=vehicles&oldid=377110>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")