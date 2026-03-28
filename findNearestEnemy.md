From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Finds the nearest enemy to the specified position. Returns a null object if the object's group does not [know about](knowsAbout "knowsAbout") any enemies. This command will return nearest object that is known to the unit and is considered enemy. An empty vehicle that is part of enemy group assets (see [addVehicle](addVehicle "addVehicle")) can be returned as valid nearest target.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   object findNearestEnemy position

Parameters:
:   object: [Object](Object "Object")
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position")

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   _myNearestEnemy [=](a___b) (<units> _myGroup <select> 0) findNearestEnemy <player>;

Example 2:
:   _myNearestEnemy [=](a___b) <player> findNearestEnemy <player>;

### Additional Information

See also:
:   [targets](targets "targets") [targetsQuery](targetsQuery "targetsQuery") [nearTargets](nearTargets "nearTargets") [targetsAggregate](targetsAggregate "targetsAggregate") [targetKnowledge](targetKnowledge "targetKnowledge") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearestObjects](nearestObjects "nearestObjects") [nearObjects](nearObjects "nearObjects") [nearestLocation](nearestLocation "nearestLocation") [nearEntities](nearEntities "nearEntities") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=findNearestEnemy&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=findNearestEnemy&oldid=377414>"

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