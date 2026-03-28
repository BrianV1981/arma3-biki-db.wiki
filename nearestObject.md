From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the nearest object of given type (or inherited classes) to given position within a sphere. Hardcoded radius is 50 meters.
    Unlike with [nearestObjects](nearestObjects "nearestObjects"), where distance is measured in 2D space, nearestObject will be closest object in 3D space.

    ⓘ

    * in Operation Flashpoint, only objects of the exact provided class are found.
    * if an object ID is used ([Syntax 4](#Syntax_4), see [Example 2](#Example_2)) the search range is unlimited

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax 1

Syntax:
:   nearestObject [position, type]

Parameters:
:   position: [Object](Object "Object") or [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - position to start search at
:   type: [String](String "String") - type of object (see [typeOf](typeOf "typeOf"), [class type](CfgVehicles "CfgVehicles"))

Return Value:
:   [Object](Object "Object") - nearest object, [objNull](objNull "objNull") otherwise

### Syntax 2

Syntax:
:   nearestObject position

Parameters:
:   position: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - position to start search at

Return Value:
:   [Object](Object "Object") - nearest object, [objNull](objNull "objNull") otherwise

### Syntax 3

Syntax:
:   position nearestObject typeOrId

Parameters:
:   position: [Position3D](Position#Introduction "Position") or [Position2D](Position#Introduction "Position") - position to start search at
:   typeOrId: [String](String "String") - type of object (see [typeOf](typeOf "typeOf"), [class type](CfgVehicles "CfgVehicles")) or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") Visitor id (see [getObjectID](getObjectID "getObjectID"))

Return Value:
:   [Object](Object "Object") - nearest object, [objNull](objNull "objNull") otherwise

### Syntax 4

Syntax:
:   position nearestObject id

Parameters:
:   position: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - position to start search at
:   id: [Number](Number "Number") - object Visitor id

Return Value:
:   [Object](Object "Object") - nearest object, [objNull](objNull "objNull") otherwise

### Examples

Example 1:
:   _nObject [=](a___b) nearestObject [2345, 6789];
    _nObject [=](a___b) nearestObject [<player>, "StreetLamp"];

Example 2:
:   Return the object with ID 123456:

    _nObject [=](a___b) [0,0,0] nearestObject 123456;

Example 3:
:   _nObject [=](a___b) <getPos> <player> nearestObject "StreetLamp";

Example 4:
:   Return the nearest object with ([typeOf](typeOf "typeOf") _nObject == "#XXXX") -> #mark, #slop, etc. Unlimited search range:

    _nObject [=](a___b) _position nearestObject -1;

    Return the nearest object with ([typeOf](typeOf "typeOf") _nObject != ""). Search range is 50m:

    _nObject [=](a___b) nearestObject _position;

Example 5:
:   (See also [allMissionObjects](allMissionObjects "allMissionObjects")):

    _blood [=](a___b) nearestObject [<player>, "#slop"];
    _step [=](a___b) nearestObject [<player>, "#mark"];
    _track [=](a___b) nearestObject [<player>, "#track"];
    _crater [=](a___b) nearestObject [<player>, "#crater"];

### Additional Information

See also:
:   [nearestObjects](nearestObjects "nearestObjects") [nearObjectsReady](nearObjectsReady "nearObjectsReady") [nearObjects](nearObjects "nearObjects") [objectFromNetId](objectFromNetId "objectFromNetId") [nearEntities](nearEntities "nearEntities") [entities](entities "entities") [object](object "object") [nearestBuilding](nearestBuilding "nearestBuilding") [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects") [nearestMines](nearestMines "nearestMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=nearestObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Gnashes](offline_stub "User:Gnashes") - [c](offline_stub "Special:Contributions/Gnashes")
:   Posted on Jan 29, 2019 - 15:31 (UTC)
:   The ID for Syntax 4 may be dynamically obtained via the following (as of Arma 3 v1.88):
    (for Arma 3 v2.10 or newer, use [getObjectID](getObjectID "getObjectID") instead)

    // returns Object Terrain/Visitor ID, or -1 if no ID found (invalid/null object)
    <cursorObject> <call> {
    <private> _obj [=](a___b) <str> (<param> [0, <objNull>]);
    <private> _id [=](a___b) -1;
    <private> _find [=](a___b) ((_obj <find> "#") [+](_) 2);
    <if> (_find [>](a_greater_b) 1) <then>
    {
    <private> _len [=](a___b) ((_obj <find> ":") <-> _find);
    _id [=](a___b) _obj <select> [_find, _len];
    <parseNumber> _id;
    };
    _id
    };

[blackfisch](offline_stub "User:Blackfisch (page does not exist)") - [c](offline_stub "Special:Contributions/blackfisch")
:   Posted on Feb 12, 2020 - 08:55 (UTC)
:   Note, that if you want to check for the nearest Unit you have to check for CAManBase instead of Man, since Man will also return any wildlife population in that area:

    nearestObject [<player>, "Man"]; // could possibly return rabbits or other wildlife
    nearestObject [<player>, "CAManBase"]; // only returns units

Retrieved from "<https://community.bistudio.com/wiki?title=nearestObject&oldid=377544>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")