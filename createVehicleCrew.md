From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates vehicle crew corresponding to the provided vehicle's [faction](faction "faction"). If the vehicle is already occupied, the command will only create missing crew in the existing vehicle's group.  
    To find out which crew will be created, use [BIS_fnc_vehicleCrewTurrets](BIS_fnc_vehicleCrewTurrets "BIS fnc vehicleCrewTurrets").

    This command:

    | Does | Does not |
    | --- | --- |
    | * [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26") create a group if one is needed (otherwise uses <group> _vehicle) * create a driver if the vehicle needs one (`hasDriver = 1;` in config) * create [all non-FFV turrets](allTurrets "allTurrets") gunners (if the turret needs one - config {`hasGunner` without `dontCreateAI`) * create crew with **[ranks](rank "rank")** - with the driver as "LIEUTENANT" and all turret units as "SERGEANT", unlike a crewed vehicle placed in [Eden Editor](offline_stub "Category:Eden Editor") where all units are "PRIVATE". | * [add vehicle](addVehicle "addVehicle") to the group, unlike a crewed vehicle placed in [Eden Editor](offline_stub "Category:Eden Editor"). See [BIS_fnc_spawnVehicle](BIS_fnc_spawnVehicle "BIS fnc spawnVehicle") to spawn a crew-full vehicle with group addition * create cargo units. |

Multiplayer:
:   This command seems to be [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") with UAVs.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax 1

Syntax:
:   createVehicleCrew vehicle

Parameters:
:   vehicle: [Object](Object "Object") - vehicle to populate with crew

Return Value:
:   [Group](Group "Group") - the group of the created crew (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94"); before that returned [Nothing](Nothing "Nothing"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Syntax 2

Syntax:
:   group createVehicleCrew vehicle

Parameters:
:   group: [Group](Group "Group") - group to put crew in
:   vehicle: [Object](Object "Object") - vehicle to populate with crew

Return Value:
:   [Group](Group "Group") - the group of the created crew or [grpNull](grpNull "grpNull")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Syntax 3

Syntax:
:   side createVehicleCrew vehicle

Parameters:
:   side: [Side](Side "Side") - side to create crew on
:   vehicle: [Object](Object "Object") - vehicle to populate with crew

Return Value:
:   [Group](Group "Group") - the group of the created crew or [grpNull](grpNull "grpNull")

### Examples

Example 1:
:   _veh [=](a___b) <createVehicle> ["B_MRAP_01_F", <getMarkerPos> "createVeh", [], 0, "NONE"];
    createVehicleCrew _veh;

Example 2:
:   _veh [=](a___b) <createVehicle> ["O_MRAP_02_hmg_F", <position> <player>, [], 0, "NONE"];
    createVehicleCrew _veh;
    {
    <diag_log> [[_x](Magic_Variables#x), <faction> [_x](Magic_Variables#x), <side> [_x](Magic_Variables#x), <side> <group> [_x](Magic_Variables#x)];
    } <forEach> <crew> _veh;
    // [O Alpha 1-1:1,"OPF_F",EAST,EAST]
    // [O Alpha 1-1:2,"OPF_F",EAST,EAST]

### Additional Information

See also:
:   [deleteVehicleCrew](deleteVehicleCrew "deleteVehicleCrew") [moveInDriver](moveInDriver "moveInDriver") [moveInGunner](moveInGunner "moveInGunner") [moveInCommander](moveInCommander "moveInCommander") [moveInTurret](moveInTurret "moveInTurret") [moveInCargo](moveInCargo "moveInCargo") [BIS_fnc_spawnVehicle](BIS_fnc_spawnVehicle "BIS fnc spawnVehicle")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createVehicleCrew&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[SilentSpike](offline_stub "User:SilentSpike") - [c](offline_stub "Special:Contributions/SilentSpike")
:   Posted on Aug 20, 2014 - 14:01 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

    As of Arma 3 v1.26 the command will work on non-empty vehicles. If any of the crew defined in config are missing they will be added.

[DrPastah](offline_stub "User:DrPastah") - [c](offline_stub "Special:Contributions/DrPastah")
:   Posted on Dec 22, 2015 - 14:19 (UTC)
:   createVehicleCrew does not work with Transport Unload waypoints for helicopters. You need to spawn the pilots separately and then get them into the helicopter in order to get Transport Unload waypoints to work.

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jun 02, 2017 - 03:26 (UTC)
:   The particular seats to which units are added depend on the dontCreateAI property, the hasDriver property of the base class, and the hasGunner propery of turret classes.  
    For instance, the following snippet calculates how many seats will be occupied by the created crew:

    <private> _vehCfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) <typeOf> _vehicle;
    <private> _crewCount [=](a___b) {
    <round> <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "dontCreateAI") [<](a_less_b) 1 [&&](a____b)
    (([_x](Magic_Variables#x) [==](a____b) _vehCfg [&&](a____b) { <round> <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "hasDriver") [>](a_greater_b) 0 }) [||](a_or_b)
    ([_x](Magic_Variables#x) [!=](a____b) _vehCfg [&&](a____b) { <round> <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "hasGunner") [>](a_greater_b) 0 }))
    } <count> ([_vehicle, <configNull>] <call> <BIS_fnc_getTurrets>);

    Also, I've written a function to create a UAV crew for a specific side: <https://gist.github.com/AgentRev/cb25d30e464f2239b6cee51fa0110c78>

Retrieved from "<https://community.bistudio.com/wiki?title=createVehicleCrew&oldid=369241>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")