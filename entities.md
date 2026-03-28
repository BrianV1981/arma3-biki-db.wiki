From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a list of all alive and dead entities of the given type or deriving from the given type. Units in vehicles are ignored with the primary syntax.

    ⓘ

    **Optimisation tip**: Keep number of types in both *includeTypes* and *excludeTypes* arrays to a minimum by possibly using parent/base classes.  
    If you have to use several types, arrange them in order so that the more common types go at the beginning of the array.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   entities type

Parameters:
:   type: [String](String "String") - if an empty string "" is provided, all entities are returned

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

### Alternative Syntax

Syntax:
:   entities [typesInclude, typesExclude, includeCrews, excludeDead]

Parameters:
:   typesInclude: [Array](Array "Array") - in format [type1, type2, ...typeN], where type is a [String](String "String"). Empty array [] means include every entity. Method used for filtering - [isKindOf](isKindOf "isKindOf")
:   typesExclude: [Array](Array "Array") - in format [type1, type2, ...typeN], where type is a [String](String "String"). Empty array [] means exclude no entity. Method used for filtering - [isKindOf](isKindOf "isKindOf")
:   includeCrews: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) include crews currently in vehicles
:   excludeDead: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) exclude dead entities

Return Value:
:   [Array](Array "Array")

### Examples

Example 1:
:   _allCars [=](a___b) entities "Car";

Example 2:
:   Return all alive entities on the map:

    _allAlive [=](a___b) entities [[], [], <true>, <true>];

Example 3:
:   Return dead and alive entities but logic:

    _notLogic [=](a___b) entities [[], ["Logic"], <true>];

Example 4:
:   Return all alive [west](west "west") soldiers on foot:

    _footSoldiers [=](a___b) entities [["SoldierWB"], [], <false>, <true>];

### Additional Information

See also:
:   [nearEntities](nearEntities "nearEntities") [allGroups](allGroups "allGroups") [allUnits](allUnits "allUnits") [units](units "units") [vehicles](vehicles "vehicles") [agents](agents "agents") [playableUnits](playableUnits "playableUnits") [switchableUnits](switchableUnits "switchableUnits") [allPlayers](allPlayers "allPlayers") [allDead](allDead "allDead") [allDeadMen](allDeadMen "allDeadMen") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allCurators](allCurators "allCurators") [allObjects](allObjects "allObjects") [allMissionObjects](allMissionObjects "allMissionObjects") [allSimpleObjects](allSimpleObjects "allSimpleObjects") [allMines](allMines "allMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=entities&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=entities&oldid=377164>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")