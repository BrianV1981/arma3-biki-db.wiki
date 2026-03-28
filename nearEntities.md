From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![sphere radius.jpg](/wikidata/images/thumb/a/ae/sphere_radius.jpg/200px-sphere_radius.jpg)](offline_stub)

    Finds entities inside a sphere with the given radius. If the alternative syntax is used, only entities of given types or subtypes are listed.
    Entities returned are not sorted by distance.

    The main syntax does not return dead entities or entities inside vehicles. If you need to return those, use the [alternative syntax](#Syntax_3) (with *includeCrew* set to [true](true "true")) or the [entities](entities "entities") command.

    ⓘ

    This command is [much faster](Code_Optimisation#nearEntities_and_nearestObjects "Code Optimisation") than [nearestObjects](nearestObjects "nearestObjects") for on-foot soldier and vehicle detection.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax 1

Syntax:
:   position nearEntities radius

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - search centre
:   radius: [Number](Number "Number") - radius of the sphere

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - not sorted

### Syntax 2

Syntax:
:   position nearEntities [type, radius]

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - search centre
:   type: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - type(s) to search for. See [isKindOf](isKindOf "isKindOf")
:   radius: [Number](Number "Number") - radius of the sphere

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - not sorted

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   area nearEntities [types, matchExactType, aliveOnly, includeCrew]

Parameters:
:   area: [String](String "String"), [Object](Object "Object") or [Array](Array "Array"):

    * [String](String "String") - marker name
    * [Object](Object "Object") - trigger
    * [Array](Array "Array") - format [center, a, b, angle, isRectangular, c] or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") [center, a, b, angle, isRectangular, c, usePosWorld] (see [inArea](inArea "inArea"))
:   types: [Array](Array "Array") of [Strings](String "String") - type(s) to search for or [] empty array to return every type
:   matchExactType: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") for an exact type match, [false](false "false") for an [isKindOf](isKindOf "isKindOf") match
:   aliveOnly: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to ignore dead entities, [false](false "false") to include them
:   includeCrew: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include crew of vehicles in search

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - not sorted

### Examples

Example 1:
:   _list [=](a___b) <player> nearEntities 20;
    _list [=](a___b) <ASLToAGL> <getPosASL> <player> nearEntities 50;
    _list [=](a___b) <player> nearEntities ["Man", 1000];
    _list [=](a___b) <ASLToAGL> <getPosASL> <player> nearEntities ["LaserTarget", 3000];
    _list [=](a___b) <player> nearEntities [["Car", "Motorcycle", "Tank"], 50];
    _list [=](a___b) <ASLToAGL> <getPosASL> <player> nearEntities [["Man", "Air", "Car", "Motorcycle", "Tank"], 200];

### Additional Information

See also:
:   [entities](entities "entities") [findNearestEnemy](findNearestEnemy "findNearestEnemy") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearestObjects](nearestObjects "nearestObjects") [nearObjects](nearObjects "nearObjects") [nearestLocation](nearestLocation "nearestLocation") [nearTargets](nearTargets "nearTargets") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearEntities&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=nearEntities&oldid=377403>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")