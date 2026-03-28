From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.57") [1.57](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.57")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns all objects of the given type that are currently present in the mission. In some cases, the [entities](entities "entities") and [allObjects](allObjects "allObjects") commands are much faster alternatives to this command.  
    Some of the special types that can be detected with this command (and with [nearestObject](nearestObject "nearestObject")):

    * "" - returns everything, e.g. agents, bees, mosquitoes, footprints, armed mines, ...
    * "all" - more restrictive than "": no ambient insects, only agents such as rabbits and snakes, no footprints, tracks, no armed mines
    * "#slop" - blood drops
    * "#mark" - unit footprints
    * "#track" - vehicle tracks
    * "#crater" - explosion craters on the ground
    * "#crateronvehicle" - bullet marks on vehicles
    * "#explosion" - explosions
    * "#objectdestructed" - building, tree or bush destruction
    * "#soundonvehicle" - sounds created with [say3D](say3D "say3D") for example
    * "#dynamicsound" - sound sources created using [createSoundSource](createSoundSource "createSoundSource")
    * "EmptyDetector" - all [Triggers](Trigger "Trigger")
    * "Logic" - all game logics

    ⚠

    This command is quite performance heavy. Use with caution!

Multiplayer:
:   [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is ~5 times faster on a dedicated server than on a client. Reason unknown.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   allMissionObjects type

Parameters:
:   type: [String](String "String")

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   _airObjects [=](a___b) allMissionObjects "Air";

Example 2:
:   { <deleteVehicle> [_x](Magic_Variables#x); } <forEach> (allMissionObjects "");

Example 3:
:   _allMObjects [=](a___b) allMissionObjects "All";

### Additional Information

See also:
:   [allObjects](allObjects "allObjects") [allDead](allDead "allDead") [allGroups](allGroups "allGroups") [allUnits](allUnits "allUnits") [entities](entities "entities") [vehicles](vehicles "vehicles") [allMines](allMines "allMines") [allSimpleObjects](allSimpleObjects "allSimpleObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allMissionObjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allMissionObjects&oldid=369567>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.57](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.57")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")