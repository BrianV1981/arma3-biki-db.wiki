From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a list of nearest objects of the given types to the given position or object, within the specified distance. If more than one object is found they will be ordered by proximity, the closest one will be first in the array. If an object is given as the center and the filter criteria applies to it, it will be the first result in the list. Alternatively, you can use [nearObjects](nearObjects "nearObjects") command, which doesn't sort results.
      
      
    A list of ClassName types (e.g Tank) can be found in [CfgVehicles](offline_stub "Category:CfgVehicles").

    ⚠

    This command matches objects using [isKindOf](isKindOf "isKindOf") comparison instead of direct class name [==](__ "==") comparison. As a result, if a class type is a parent, the search will return all objects that inherit from the parent as well as parent itself. This command also only finds objects that are **[entities](entities "entities")**. If you are looking for non-entity objects, see [nearObjects](nearObjects "nearObjects"), [nearestObject](nearestObject "nearestObject").

    ⚠

    Because of map object streaming, using nearestObjects or similar object finding commands over long distance from player camera may not find what you are looking for, as some objects might not exist at the time of command execution. Use [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") instead.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   nearestObjects [position, types, radius, 2Dmode]

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - where to find objects, center position.
:   types: [Array](Array "Array") - list of class name of the objects to search for. Use an empty array [] to search for all classes.
:   radius: [Number](Number "Number") - range from center position to search for objects.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
:   2Dmode: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") for 2D distance, [false](false "false") for 3D distance

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   nearestObjects [<player>, ["Car", "Tank"], 200];

Example 2:
:   nearestObjects [<player>, ["house"], 200];

Example 3:
:   nearestObjects [[2716,2949,0], ["Car", "Truck"], 100];

Example 4:
:   Return every object in 50 metres radius around player:

    nearestObjects [<player>, [], 50];

### Additional Information

See also:
:   [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") [findNearestEnemy](findNearestEnemy "findNearestEnemy") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearObjects](nearObjects "nearObjects") [nearestLocation](nearestLocation "nearestLocation") [nearEntities](nearEntities "nearEntities") [nearTargets](nearTargets "nearTargets") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearestObjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[PhilippRauch](offline_stub "User:PhilippRauch") - [c](offline_stub "Special:Contributions/PhilippRauch")
:   Posted on Apr 03, 2010 - 16:21 (UTC)
:   To get a list with alive targets for various situations use this construct:

    _nearestTargets [=](a___b) nearestObjects [_submunScanPos, ["VBS2_TANK", "TANK"], _scanArea];
    _validNearestTargets [=](a___b) [];
    { <if> (<alive> [_x](Magic_Variables#x) ) <then> { _validNearestTargets <set> [(<count> _validNearestTargets), [_x](Magic_Variables#x)]; }; } <forEach> _nearestTargets;

    results in _validNearestTargets being filled with targets == alive .. (you could use other conditions there, of course!)

[Rübe](offline_stub "User:Rübe") - [c](offline_stub "Special:Contributions/Rübe")
:   Posted on Aug 10, 2010 - 02:28 (UTC)
:   Passing an empty array to define the types will also return objects with no class at all (such as trees, bushes, stones, ...).
    Example:

    _objects [=](a___b) nearestObjects [_position, [], _radius];

    Passing the array ["All"] is not the same and will only return objects that have some sort of class.

[Katulobotomia](offline_stub "User:Katulobotomia") - [c](offline_stub "Special:Contributions/Katulobotomia")
:   Posted on Sep 11, 2013 - 14:54 (UTC)
:   If you want to detect nearby grenades for the position of a unit, for example, using 'nearestObjects' won't work. You have to use
    'nearObjects' instead.

    <count> (nearestObjects [_unit, ["GrenadeHand"], 30]); // WON'T WORK

    Won't ever return anything but 0.

    <count> (_unit <nearObjects> ["GrenadeHand", 30]); // WORKS!

    Will work.

[AgentRev01](offline_stub "User:AgentRev01") - [c](offline_stub "Special:Contributions/AgentRev01")
:   Posted on Mar 22, 2014 - 02:38 (UTC)
:   The distance from which an object is determined to be inside the radius is calculated from its model center (object modelToWorld [0,0,0]), and not the position returned by getPos/ATL/ASL. If an object is used as the origin from which to scan, distance is calculated from its model center as well.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 26, 2014 - 15:15 (UTC)
:   Return all trees in 100m radius around player:

    <private> _trees [=](a___b) [];
    {
    <if> (<str> [_x](Magic_Variables#x) <find> ": t_" [>](a_greater_b) -1) <then> {
    _trees <pushBack> [_x](Magic_Variables#x);
    };
    } <forEach> nearestObjects [<player>, [], 100];

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Aug 27, 2015 - 16:45 (UTC)
:   If you use "Man" as the class to look for, it will only find dismounted men. IE, men in vehicles will NOT be found.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jan 08, 2016 - 12:14 (UTC)
:   The first call to this command can take significantly longer than consecutive calls. But even after the objects in given radius were cached, the sorting this command performs could be quite expensive. For example to sort ~7000 object it might take up to 100ms. For performance reasons you can use [nearObjects](nearObjects "nearObjects") instead, which is basically the same command but without added sorting.

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Mar 02, 2016 - 23:09 (UTC)
:   In Arma 3, nearestObjects is partially broken and is unable to return nearby placed explosive charges or mines when searching by classnames. Use [nearObjects](nearObjects "nearObjects"), [nearestObject](nearestObject "nearestObject") or [allMines](allMines "allMines") instead.  
    Example of non-functional code:

    // always returns nothing, even if there are objects that should be returned
    nearestObjects [<position> <player>, ["APERSMine_Range_Ammo", "SatchelCharge_Remote_Ammo"], 10];

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 31, 2016 - 00:32 (UTC)
:   Since Arma 3 v1.66 the default sorting is done according to 3D distance not [distance2D](distance2D "distance2D") as before. This is an attempt to correct some very old bug in implementation.

Retrieved from "<https://community.bistudio.com/wiki?title=nearestObjects&oldid=377394>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")