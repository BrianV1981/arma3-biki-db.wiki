From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns a list of nearest mines of the given types to the given position or object, within the specified distance.
    If more than one mine are found they will be ordered by proximity by default, the closest one will be first in the array. The sorting can be turned off.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   nearestMines [position, types, radius, sort, 2Dmode]

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - search position centre
:   types: [Array](Array "Array") - list of class name of the objects to search for (uses [isKindOf](isKindOf "isKindOf") comparison instead of direct class name == comparison). Use an empty array [] to search for all classes
:   radius: [Number](Number "Number") - search range
:   sort: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to sort the results closest first, [false](false "false") to turn off sorting
:   2Dmode: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") for 2D distance, [false](false "false") for 3D distance comparison

Return Value:
:   [Array](Array "Array") - found mines as array of [Objects](Object "Object")

### Examples

Example 1:
:   nearestMines [<player>, ["MineBase"], 20];

Example 2:
:   nearestMines [<position> <player>, ["DirectionalBombBase"], 500, <true>];

Example 3:
:   nearestMines [[2716,2949,0], ["APERSTripMine_Wire_Ammo", "APERSMine_Range_Ammo"], 100, <false>, <true>];

Example 4:
:   Return every mine in 50 metres radius around player sorted by distance:

    nearestMines [<player>, [], 50];

### Additional Information

See also:
:   [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") [findNearestEnemy](findNearestEnemy "findNearestEnemy") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearObjects](nearObjects "nearObjects") [nearestLocation](nearestLocation "nearestLocation") [nearEntities](nearEntities "nearEntities") [nearTargets](nearTargets "nearTargets") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [nearestObjects](nearestObjects "nearestObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearestMines&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=nearestMines&oldid=377408>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")