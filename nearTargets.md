From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.07") [1.07](offline_stub "Category:Introduced with Armed Assault version 1.07")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a list of targets within the defined range. "Targets" are not restricted to enemy units.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   unit nearTargets range

Parameters:
:   unit: [Object](Object "Object")
:   range: [Number](Number "Number")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format [position, type, side, subjectiveCost, object, positionAccuracy]:

    * position: [Position3D](Position#Introduction "Position") - perceived position including judgment and memory errors
    * type: [String](String "String") - perceived, gives only what was recognized
    * side: [Side](Side "Side") - perceived side
    * subjectiveCost: [Number](Number "Number") - positive for enemies, more positive for more important or more dangerous enemies
    * object: [Object](Object "Object") object type, can be used to get more information if needed
    * positionAccuracy: [Number](Number "Number") - assumed accuracy of the perceived position

### Examples

Example 1:
:   <player> nearTargets 100;
    // can return e.g
    /*
    [
    [[2555.33,2535.33,1.32708],"SoldierEB",EAST,214222,EAST 1-1-A:1],
    [[2550.39,2482.5,1.32696],"SoldierWB",WEST,0,WEST 1-1-A:2]
    ]
    */

### Additional Information

See also:
:   [targets](targets "targets") [targetsQuery](targetsQuery "targetsQuery") [targetsAggregate](targetsAggregate "targetsAggregate") [targetKnowledge](targetKnowledge "targetKnowledge") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom") [findNearestEnemy](findNearestEnemy "findNearestEnemy") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearestObjects](nearestObjects "nearestObjects") [nearObjects](nearObjects "nearObjects") [nearestLocation](nearestLocation "nearestLocation") [nearEntities](nearEntities "nearEntities") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearTargets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[mrcurry](offline_stub "User:Mrcurry (page does not exist)") - [c](offline_stub "Special:Contributions/mrcurry")
:   Posted on Feb 17, 2011 - 16:00 (UTC)
:   A subjective cost greater than 0 does not necessarily mean the target is an enemy unit. **Any** unit, that have yet to be identified by the unit, have a small positive cost in the range 0 to 1.

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 15, 2012 - 17:45 (UTC)
:   The quality/detail level of the info depends on the [knowsAbout](knowsAbout "knowsAbout") value of the sourceUnit about the targetUnit:

    * For infantry:
      + ] 0 , 1.5 [ - side unknown, some position offset, identified as SoldierWB
      + [ 1.5, 1.6 [ - side identified, subjective cost set
      + [ 1.6, 2 [ - type identified better (USMC_Soldier_Base)
      + [ 2 , 3.6 [ - type identified precisely (USMC_Soldier)
      + [ 3.6, 4 ] - position identified precisely

    The values seems closely linked to the accuracy value of the given targetUnit class and its parents up in the config tree:

    * 0 class CAManBase : Man
    * 1.6 class SoldierWB : CAManBase
    * 2 class USMC_Soldier_Base : SoldierWB
    * 3.9 class USMC_Soldier : USMC_Soldier_Base

    * For tanks:
      + ] 0 , 0.03 [ - side unknown, some position offset, identified as LandVehicle
      + [ 0.03, 0.13 [ - type identified better (Tank)
      + [ 0.13, 0.3 [ - type identified better (M1A1)
      + [ 0.3 , 1.5 [ - side identified, subjective cost set
      + [ 1.5 , 3.6 [ - side identified precisely (CIV), subjective cost adjusted
      + [ 3.6 , 4 ] - position identified precisely

    The values seems closely linked to the accuracy value of the given targetUnit class and its parents up in the config tree:

    * 0 class All
    * class AllVehicles : All
      + 0.0005 class Land : AllVehicles
      + 0.02 class LandVehicle : Land
      + 0.12 class Tank : LandVehicle
      + 0.25 class M1A1 : Tank

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 17, 2012 - 16:14 (UTC)
:   * When an unit dies, it is nearTargets array gets emptied after some seconds.
    * When an unit dies, its reference will get removed from other units nearTargets' arrays immediately.
    * A target will be removed from the array after about 360 seconds without contact.

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 21, 2012 - 20:00 (UTC)
:   Position accuracy seems to be a radius in meters from the perceived position.

Retrieved from "<https://community.bistudio.com/wiki?title=nearTargets&oldid=377595>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.07](offline_stub "Category:Introduced with Armed Assault version 1.07")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")