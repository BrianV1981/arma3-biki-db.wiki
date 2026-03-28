From Bohemia Interactive Community

(Redirected from [position location](index "position location"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version")[?](offline_stub "Category:Introduced with Operation Flashpoint version (page does not exist)")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns position of an object (alias of [getPos](getPos "getPos")) or location (alias of [locationPosition](locationPosition "locationPosition")).

    ⚠

    Do **not** use this command to get an object's position in 3D. See [getPos](getPos "getPos") for an explanation and alternatives.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   position object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [PositionAGLS](Position#PositionAGLS "Position")

### Alternative Syntax

Syntax:
:   position location

Parameters:
:   location: [Location](Location "Location")

Return Value:
:   [PositionAGL](Position#PositionAGL "Position") - see [locationPosition](locationPosition "locationPosition")

    ⚠

    This position is the location's position **regardless of [attachObject](attachObject "attachObject") usage** - see [Example 3](#Example_3).

### Examples

Example 1:
:   <private> _pos [=](a___b) position <player>;

Example 2:
:   _myLocationHomePos [=](a___b) position myLocation;

Example 3:
:   <private> _location [=](a___b) <createLocation> ["b_inf", [1000, 1000], 1, 1];
    _location <attachObject> <player>;
    <locationPosition> _location; // [1916.03,5711.98,12.208]
    <getPos> _location; // [1916.03,5711.98,12.208]
    position _location; // [1000,1000,0]

### Additional Information

See also:
:   [getPos](getPos "getPos") [getPosATL](getPosATL "getPosATL") [getPosASL](getPosASL "getPosASL") [getPosASLW](getPosASLW "getPosASLW") [visiblePosition](visiblePosition "visiblePosition") [getPosVisual](getPosVisual "getPosVisual") [visiblePositionASL](visiblePositionASL "visiblePositionASL") [locationPosition](locationPosition "locationPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=position&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=position&oldid=377525>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version](offline_stub "Category:Introduced with Operation Flashpoint version (page does not exist)")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Version1 needed](offline_stub "Category:Maintenance/RV/Version1 needed")