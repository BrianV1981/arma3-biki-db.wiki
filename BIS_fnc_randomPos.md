From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Selects random position according to given params within given area

Execution:
:   [call](call "call")

Groups:
:   [Positions](offline_stub "Category:Function Group: Positions")

### Syntax

Syntax:
:   [whitelist, blacklist, code] call BIS_fnc_randomPos

Parameters:
:   whitelist: [Array](Array "Array") - whitelisted areas. If not given, whole map is used. Areas can be:

    * [Object](Object "Object") - trigger
    * [String](String "String") - marker
    * [Array](Array "Array") - in format [center, radius] or [center, [a, b, angle, rect]]
    * [Location](Location "Location") - location
:   blacklist: [Array](Array "Array") - (Optional, default []) blacklisted areas. If not given, water is blacklisted. Areas can be:

    * [Object](Object "Object") - trigger
    * [String](String "String") - marker name or special tags names: "water" - exclude water, "ground" - exclude land
    * [Array](Array "Array") - in format [center, radius] or [center, [a, b, angle, rect]]
    * [Location](Location "Location") - location
:   code: [Code](Code "Code") - (Optional, default { <true> }) custom condition which should return true for current position candidate passed in [_this](Magic_Variables#this "Magic Variables") variable to be accepted. If not specified all candidates are accepted

Return Value:
:   [Array](Array "Array") - position candidate in format [x,y,z] or [0,0] if position cannot be found

### Examples

Example 1:
:   <private> _randomPosMapNoWater [=](a___b) [] <call> BIS_fnc_randomPos;

Example 2:
:   <private> _randomPosMapNoWater [=](a___b) [<nil>, ["water"]] <call> BIS_fnc_randomPos;

Example 3:
:   <private> _randomPosMapNoLand [=](a___b) [<nil>, ["ground"]] <call> BIS_fnc_randomPos;

Example 4:
:   <private> _randomPosMap [=](a___b) [<nil>, []] <call> BIS_fnc_randomPos;

Example 5:
:   <private> _randomPosAroundPlayer [=](a___b) [[[<position> <player>, 50]], []] <call> BIS_fnc_randomPos;

### Additional Information

See also:
:   [BIS_fnc_randomPosTrigger](BIS_fnc_randomPosTrigger "BIS fnc randomPosTrigger") [BIS_fnc_getArea](BIS_fnc_getArea "BIS fnc getArea") [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_randomPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Mar 30, 2020 - 21:33 (UTC)
:   The code parameter here can be quite powerful.
    If using [Example 5](#Example_5) above, adding code as below will make the returned positions always be on a road.

    <private> _randomRoadPosAroundPlayer [=](a___b) [[[<position> <player>, 50]], [], { <isOnRoad> [_this](Magic_Variables#this) }] <call> BIS_fnc_randomPos;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_randomPos&oldid=349485>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Positions](offline_stub "Category:Function Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")