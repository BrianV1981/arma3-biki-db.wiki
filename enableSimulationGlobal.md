From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.12") [1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enable or disable simulation for given entity, globally. Has the same effect as [enableSimulation](enableSimulation "enableSimulation") when used in singleplayer.

Multiplayer:
:   ⓘ

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") the command can also be executed client-side, with a [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") argument.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   entity enableSimulationGlobal enable

Parameters:
:   entity: [Object](Object "Object")
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _myObject enableSimulationGlobal <false>;

Example 2:
:   [_object, <false>] <remoteExec> ["enableSimulationGlobal", 2];

### Additional Information

See also:
:   [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled") [enableDynamicSimulationSystem](enableDynamicSimulationSystem "enableDynamicSimulationSystem") [dynamicSimulationSystemEnabled](dynamicSimulationSystemEnabled "dynamicSimulationSystemEnabled") [enableDynamicSimulation](enableDynamicSimulation "enableDynamicSimulation") [dynamicSimulationEnabled](dynamicSimulationEnabled "dynamicSimulationEnabled") [setDynamicSimulationDistance](setDynamicSimulationDistance "setDynamicSimulationDistance") [dynamicSimulationDistance](dynamicSimulationDistance "dynamicSimulationDistance") [setDynamicSimulationDistanceCoef](setDynamicSimulationDistanceCoef "setDynamicSimulationDistanceCoef") [dynamicSimulationDistanceCoef](dynamicSimulationDistanceCoef "dynamicSimulationDistanceCoef") [triggerDynamicSimulation](triggerDynamicSimulation "triggerDynamicSimulation") [canTriggerDynamicSimulation](canTriggerDynamicSimulation "canTriggerDynamicSimulation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableSimulationGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 21, 2014 - 15:33 (UTC)
:   Units that have been previously subjected to <enableSimulation> <false> or enableSimulationGlobal <false> may stay unrecognised for a long time even after simulation was re-enabled, returning [objNull](objNull "objNull") as [cursorTarget](cursorTarget "cursorTarget"). Force revealing units with [reveal](reveal "reveal") command usually solves the problem. For example:

    <player> <reveal> previouslySimDisabledUnit;

Retrieved from "<https://community.bistudio.com/wiki?title=enableSimulationGlobal&oldid=329206>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")