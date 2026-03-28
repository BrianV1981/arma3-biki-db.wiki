From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Selects a position that provides overwatch onto another position.

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")

### Syntax

Syntax:
:   [target, maxDistance, minDistance, minHeightAbove, searchCentre] call BIS_fnc_findOverwatch

Parameters:
:   target: [Position3D](Position#Introduction "Position") - **not** an object
:   maxDistance: [Number](Number "Number") - (Optional, default 500) maximum distance from target in meters
:   minDistance: [Number](Number "Number") - (Optional, default 100) minimum distance from target in meters
:   minHeightAbove: [Number](Number "Number") - (Optional, default 50) minimum height in relation to target in meters
:   searchCentre: [Position3D](Position#Introduction "Position") - (Optional, default *target*) position to start looking from, if different from target pos

Return Value:
:   [Position](Position "Position") - *target* position if no result were found

### Examples

Example 1:
:   [<getPosATL> enemyTank, 300, 75, 20, <getPosATL> <player>] <call> BIS_fnc_findOverwatch;

### Additional Information

See also:
:   [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_findOverwatch&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Oct 19, 2018 - 21:40 (UTC)
:   Note that this function returns a 2D position, that is, an array containing an x and a y value, but no z (no altitude).

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Apr 15, 2020 - 13:53 (UTC)
:   Further note that when this function fails to find an overwatch position and returns the *target*, the x and y components will be exactly the same, but the z might not be.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_findOverwatch&oldid=327931>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")