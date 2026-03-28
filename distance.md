From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![distance2D.jpg](/wikidata/images/thumb/b/b5/distance2D.jpg/400px-distance2D.jpg)](offline_stub)

    Returns a distance in meters between [Objects](Object "Object"), [Positions](Position "Position") or [Locations](Location "Location").

    ⚠

    If positions are supplied as arguments, the coordinates are treated as [PositionAGL](Position#PositionAGL "Position"). If [Position2D](Position#Introduction "Position") is supplied, z is assumed 0. If you need distance between two [Position3D](Position#Position3D "Position") coordinates, use [vectorDistance](vectorDistance "vectorDistance").

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax 1

Syntax:
:   param1 distance param2

Parameters:
:   param1: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position")
:   param2: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position")

Return Value:
:   [Number](Number "Number") - distance in meters or 1e10 if distance cannot be calculated

### Syntax 2

Syntax:
:   location1 distance location2

Parameters:
:   location1: [Location](Location "Location") or [Position](Position "Position") or [Position2D](Position#Introduction "Position")
:   location2: [Location](Location "Location") or [Position](Position "Position") or [Position2D](Position#Introduction "Position")

Return Value:
:   [Number](Number "Number") - distance in meters or 1e10 if distance cannot be calculated

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   a distance b

Parameters:
:   a: [Number](Number "Number")
:   b: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") - distance c calculated as c = sqrt(a * a + b * b);

### Examples

Example 1:
:   _meters [=](a___b) <player> distance _object;

Example 2:
:   _meters [=](a___b) <player> distance [1,2,3];

Example 3:
:   _meters [=](a___b) [1,2,3] distance [4,5,6];

Example 4:
:   _meters [=](a___b) <position> <player> distance <nearestLocation> [<position> <player>, "hill"];

### Additional Information

See also:
:   [distanceSqr](distanceSqr "distanceSqr") [vectorDistance](vectorDistance "vectorDistance") [distance2D](distance2D "distance2D")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=distance&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sudden Death](offline_stub "User:Sudden Death") - [c](offline_stub "Special:Contributions/Sudden Death")
:   Posted on Feb 14, 2007 - 16:47 (UTC)
:   Distance to position3D (array) does not work with Operation Flashpoint, only objects
    Armed Assault:
    position3D (array) and object works

[Rommel](offline_stub "User:Rommel") - [c](offline_stub "Special:Contributions/Rommel")
:   Posted on Mar 10, 2010 - 07:54 (UTC)
:   This returns the map distance, not the vector distance, [0,0,0] distance [0,0,1] can be >1 or <1, not exactly 1; unlike the vector math.

[Igneous01](offline_stub "User:Igneous01") - [c](offline_stub "Special:Contributions/Igneous01")
:   Posted on Aug 03, 2012 - 10:15 (UTC)
:   If a position in format [x, y, z] is provided for both arguments, distance also checks the z dimension as well. Ie:
    player distance [0,0,200]
    will return 200, if the player is at this position at ground/sea level.

[AgentRev01](offline_stub "User:AgentRev01") - [c](offline_stub "Special:Contributions/AgentRev01")
:   Posted on Mar 23, 2014 - 02:52 (UTC)
:   When objects are supplied as arguments, distance is calculated from their model center (object modelToWorld [0,0,0]), and not the position returned by getPos/ATL/ASL.  
    However, this is not relevant for units, as their model center matches their world position.

Retrieved from "<https://community.bistudio.com/wiki?title=distance&oldid=377523>"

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
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")