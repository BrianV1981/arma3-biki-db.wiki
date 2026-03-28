From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enables or disables [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") for an object or group.

    ⚠

    Dynamic simulation for AI units operates on [Groups](Group "Group"):

    _unit enableDynamicSimulation <true>; // Does not work
    <group> _unit enableDynamicSimulation <true>; // Works

    It is not possible to enable dynamic simulation for groups that contain a player unit.

    ⓘ

    This command has no effect on *mines*!

Groups:
:   [Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")

### Syntax

Syntax:
:   target enableDynamicSimulation enable

Parameters:
:   target: [Object](Object "Object") or [Group](Group "Group")
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _myObject enableDynamicSimulation <true>;

### Additional Information

See also:
:   [enableDynamicSimulationSystem](enableDynamicSimulationSystem "enableDynamicSimulationSystem") [dynamicSimulationSystemEnabled](dynamicSimulationSystemEnabled "dynamicSimulationSystemEnabled") [dynamicSimulationEnabled](dynamicSimulationEnabled "dynamicSimulationEnabled") [setDynamicSimulationDistance](setDynamicSimulationDistance "setDynamicSimulationDistance") [dynamicSimulationDistance](dynamicSimulationDistance "dynamicSimulationDistance") [setDynamicSimulationDistanceCoef](setDynamicSimulationDistanceCoef "setDynamicSimulationDistanceCoef") [dynamicSimulationDistanceCoef](dynamicSimulationDistanceCoef "dynamicSimulationDistanceCoef") [triggerDynamicSimulation](triggerDynamicSimulation "triggerDynamicSimulation") [canTriggerDynamicSimulation](canTriggerDynamicSimulation "canTriggerDynamicSimulation") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled") [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableDynamicSimulation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ansin11](offline_stub "User:Ansin11") - [c](offline_stub "Special:Contributions/ansin11")
:   Posted on Jan 21, 2026 - 18:41 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

    According to Discord user Marko, dynamic simulation for vehicles has to be enabled before the vehicle is crewed. Calling _vehicle enableDynamicSimulation <true> on a vehicle that already has a crew does not enable dynamic simulation for the vehicle (even if dynamic simulation for the crew is already enabled).

    The following example illustrates how a crewed vehicle with working dynamic simulation is created:

    <private> _vehicle [=](a___b) <createVehicle> ["B_APC_Wheeled_01_cannon_F", [0,0,0], [], 0, "NONE"];
    _vehicle enableDynamicSimulation <true>;
    <private> _group [=](a___b) <createGroup> <west>;
    [_vehicle, _group] <call> <BIS_fnc_spawnCrew>;
    _group enableDynamicSimulation <true>;

Retrieved from "<https://community.bistudio.com/wiki?title=enableDynamicSimulation&oldid=378012>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")