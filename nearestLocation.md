From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return the closest location of specified class to a given position. Checked range is unlimited (i.e. covers the whole map).

    ⓘ

    Although locations can be placed in 3D with [setPosition](setPosition "setPosition"), [nearestLocations](nearestLocations "nearestLocations") search is conducted in 2D.

Groups:
:   [Locations](offline_stub "Category:Command Group: Locations")

### Syntax

Syntax:
:   nearestLocation [position, locationType, maxDistance]

Parameters:
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position")
:   locationType: [String](String "String") of a location class name. If "" is supplied, any nearest location is returned. Since Arma 3 2.14 locationType could be an [Array](Array "Array") of location types. See [Location Types](Location#Location_Types "Location")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
:   maxDistance: [Number](Number "Number") - (Optional) max search radius. Default - unlimited range.

Return Value:
:   [Location](Location "Location")

### Examples

Example 1:
:   _nearestCity [=](a___b) nearestLocation [<getPos> <player>, "nameCity"];

Example 2:
:   _anyNearestLocation [=](a___b) nearestLocation [<player>, ""];

### Additional Information

See also:
:   [findNearestEnemy](findNearestEnemy "findNearestEnemy") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestObject](nearestObject "nearestObject") [nearestObjects](nearestObjects "nearestObjects") [nearObjects](nearObjects "nearObjects") [nearEntities](nearEntities "nearEntities") [nearTargets](nearTargets "nearTargets") [nearSupplies](nearSupplies "nearSupplies") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearRoads](nearRoads "nearRoads") [Location Types](Location#Location_Types "Location") [locationPosition](locationPosition "locationPosition") [nearestLocations](nearestLocations "nearestLocations") [createLocation](createLocation "createLocation") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearestLocation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=nearestLocation&oldid=377409>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")