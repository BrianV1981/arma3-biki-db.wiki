From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns array of requested objects as fast as the engine allows it. The objects can be requested by object type and simulation kind.

    ⓘ

    This command does not return terrain placed objects (except for terrain objects with lights, such as lamp posts, etc. which can be found in the slow entities collection). To get all terrain objects, use [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") instead.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   objectType allObjects objectCollection

Parameters:
:   objectType: [Number](Number "Number") - type can be a combination of types according to bit flag operation (see [getObjectType](getObjectType "getObjectType")):

    * -1 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") All types incl. nulls (nulls exist with 'objectCollection' 7 and 8)
    * 1 - Primary - normal object placed in Terrain Builder, part of landscape
    * 2 - Network - road placed in Terrain Builder, part of landscape
    * 4 - Temporary - temporary object (like vehicle tracks)
    * 8 - TypeVehicle - entity added by game
    * 16 - TypeTempVehicle - temporary entity
    * 32 - LandDecal - land decal

    For example if required objects are both TerrainBuilder-placed (**1**) and dynamically placed (**8**) the combination type will be 8 + 1 = **9**

    ⓘ

    Use **63** (1 + 2 + 4 + 8 + 16 + 32) to return objects of all types (excl. nulls).
:   objectCollection: [Number](Number "Number") - supported values:

    * 0 - Slow (and very slow) entities: some houses, rubbles, street lamps, churches, etc
    * 1 - Normal entities: vehicles etc
    * 2 - Fast entities: shots and other high precision entities
    * 3 - Cloudlets: smokes, dust, etc
    * 4 - Out vehicles: objects that are not listed anywhere else, holders, etc
    * 5 - Animals: animals, birds, insects, etc
    * 6 - Mines: mines
    * 7 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") Sensor map: ordered triggers. When trigger is created it is added to this collection in the order of creation. When deleted it becomes null. Use 'objectType' -1 to include nulls
    * 8 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") Vehicle map: ordered vehicles. When vehicle is created it is added to this collection in the order of creation. When deleted it becomes null. Use 'objectType' -1 to include nulls
    * 9 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") Vehicles and [crew](crew "crew"): normal entities as in 1 as well as crew if an entity is a vehcile with crew.
    * 10 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") Windlets: all objects of the type '#windlet'.
    * 11 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") Active windlets: all objects of the type '#windlet' which are enabled.

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

### Alternative Syntax

Syntax:
:   objectType allObjects objectCollection

Parameters:
:   objectType: [String](String "String") - type of the objects (will exact match return of [typeOf](typeOf "typeOf"))
:   objectCollection: [Number](Number "Number") - see main syntax above

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   <private> _visitorBuildings [=](a___b) 1 allObjects 0;

Example 2:
:   <private> _userPlacedBuildings [=](a___b) 8 allObjects 0;

Example 3:
:   <onEachFrame>
    {
    <hintSilent> <str>
    [
    <count> (63 allObjects 0),
    <count> (63 allObjects 1),
    <count> (63 allObjects 2),
    <count> (63 allObjects 3),
    <count> (63 allObjects 4),
    <count> (63 allObjects 5),
    <count> (63 allObjects 6)
    ];
    };

Example 4:
:   <private> _allGroundWeaponHolders [=](a___b) "GroundWeaponHolder" allObjects 0;
    <private> _allSimulatedWeaponHolders [=](a___b) "WeaponHolderSimulated" allObjects 1;

### Additional Information

See also:
:   [getObjectFOV](getObjectFOV "getObjectFOV") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [createSimpleObject](createSimpleObject "createSimpleObject") [allMissionObjects](allMissionObjects "allMissionObjects") [setObjectViewDistance](setObjectViewDistance "setObjectViewDistance") [getObjectViewDistance](getObjectViewDistance "getObjectViewDistance") [objectParent](objectParent "objectParent") [object](object "object") [getObjectType](getObjectType "getObjectType") [allPlayers](allPlayers "allPlayers") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [playableUnits](playableUnits "playableUnits") [switchableUnits](switchableUnits "switchableUnits") [units](units "units") [vehicles](vehicles "vehicles") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allCurators](allCurators "allCurators") [playersNumber](playersNumber "playersNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allObjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Nov 30, 2022 - 17:32 (UTC)
:   This command (63 allObjects 0) will return lamps or poles but not houses. Use [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") instead.

Retrieved from "<https://community.bistudio.com/wiki?title=allObjects&oldid=377077>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")