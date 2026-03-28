From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Function to find the nearest Object or position from a list, when compared to a given reference.

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")

### Syntax

Syntax:
:   [items, origin] call BIS_fnc_nearestPosition

Parameters:
:   items: [Array](Array "Array") of [Object](Object "Object"), [Location](Location "Location"), [Group](Group "Group"), [String](String "String") (marker) **and/or** [Position](Position "Position") - note that for a group, **leader's position** is used
:   origin: [Object](Object "Object"), [Location](Location "Location"), [Group](Group "Group"), [String](String "String") (marker) or [Position](Position "Position")

Return Value:
:   [Object](Object "Object"), [Location](Location "Location"), [Group](Group "Group"), [String](String "String") (marker) or [Position](Position "Position") - the closest from *items*

### Examples

Example 1:
:   // Find the nearest marker from player
    _nearestMarker [=](a___b) [<allMapMarkers>, <player>] <call> BIS_fnc_nearestPosition;

Example 2:
:   // Find the nearest marker to trigger using trigger onActivation code
    _nearestMarker [=](a___b) [<allMapMarkers>, [thisTrigger](Magic_Variables#thisTrigger)] <call> BIS_fnc_nearestPosition;

### Additional Information

See also:
:   [nearObjects](nearObjects "nearObjects") [nearestObject](nearestObject "nearestObject") [nearestObjects](nearestObjects "nearestObjects") [BIS_fnc_nearestPoint](BIS_fnc_nearestPoint "BIS fnc nearestPoint") [BIS_fnc_nearestNum](BIS_fnc_nearestNum "BIS fnc nearestNum") [BIS_fnc_nearestRoad](BIS_fnc_nearestRoad "BIS fnc nearestRoad") [BIS_fnc_nearestHelipad](BIS_fnc_nearestHelipad "BIS fnc nearestHelipad") [BIS_fnc_isPosBlacklisted](BIS_fnc_isPosBlacklisted "BIS fnc isPosBlacklisted")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_nearestPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_nearestPosition&oldid=328399>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")