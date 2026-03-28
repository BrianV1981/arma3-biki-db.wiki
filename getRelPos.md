From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns position that is given distance and relative direction away from original object. The alternative syntax available from Arma 3 v 2.14, returns the position offset of the attached object. If the animated memory point is used for attachment, the offset is calculated in  [render scope](Simulation_vs_Render_Time_Scope#Render_Time_Scope "Simulation vs Render Time Scope").

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   object getRelPos [distance, direction]

Parameters:
:   object: [Object](Object "Object") - object
:   distance: [Number](Number "Number") - distance from object
:   direction: [Number](Number "Number") - direction relative to object's current direction

Return Value:
:   [PositionAGL](Position#PositionAGL "Position")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   obj1 getRelPos obj2

Parameters:
:   obj1: [Object](Object "Object") - parent object
:   obj2: [Object](Object "Object") - attached object

Return Value:
:   [PositionRelative](Position#PositionRelative "Position")

### Examples

Example 1:
:   Find position 100 metres away at player's 3 o'clock:

    _relpos [=](a___b) <player> getRelPos [100, 90];

### Additional Information

See also:
:   [getPos](getPos "getPos") [getPosASLVisual](getPosASLVisual "getPosASLVisual") [getPosATLVisual](getPosATLVisual "getPosATLVisual") [visiblePositionASL](visiblePositionASL "visiblePositionASL") [visiblePosition](visiblePosition "visiblePosition") [position](position "position") [getPosATL](getPosATL "getPosATL") [getPosASL](getPosASL "getPosASL") [getPosASLW](getPosASLW "getPosASLW")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getRelPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[talkingtoaj](offline_stub "User:Talkingtoaj") - [c](offline_stub "Special:Contributions/talkingtoaj")
:   Posted on Mar 03, 2016 - 15:53 (UTC)
:   [getPos](getPos "getPos") vs getRelPos: getRelPos operates similarly to [getPos](getPos "getPos") except in getRelPos the direction is calculated 'relative' to the current object direction whereas [getPos](getPos "getPos")'s direction is from North. Thus while [getPos](getPos "getPos") can take a position array as it is starting point, getRelPos requires an object with its own azimut heading.

Retrieved from "<https://community.bistudio.com/wiki?title=getRelPos&oldid=377397>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")