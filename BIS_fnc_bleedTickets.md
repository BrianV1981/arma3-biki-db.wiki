From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.10") [1.10](offline_stub "Category:Introduced with Arma 3 version 1.10")

Hover & click on the images for description

### Description

Description:
:   Function that handles bleeding ticket system. Tickets are set beforehand using [BIS_fnc_respawnTickets](BIS_fnc_respawnTickets "BIS fnc respawnTickets").

Execution:
:   [call](call "call")

Multiplayer:
:   Server-side execution only.

Groups:
:   [Missions](offline_stub "Category:Function Group: Missions")

### Syntax

Syntax:
:   [sides, dominanceRatio, bleedingAmount, bleedingDelay] call BIS_fnc_bleedTickets

Parameters:
:   sides: [Array](Array "Array") - (Optional, default All sides) array of effected sides
:   dominanceRatio: [Number](Number "Number") - (Optional, default 0.5) dominance ratio, values from 0 to 1. Determines how much of a sector a side must hold for bleeding tickets to start
:   bleedingAmount: [Number](Number "Number") - (Optional, default 3) amount of tickets bled every step. Optional parameter
:   bleedingDelay: [Object](Object "Object") - (Optional, default 5) delay in seconds between every bleeding step

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <call> BIS_fnc_bleedTickets;

Example 2:
:   [[<west>, <east>], 1, 1, 10] <call> BIS_fnc_bleedTickets;

### Additional Information

See also:
:   [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler") [BIS_fnc_respawnTickets](BIS_fnc_respawnTickets "BIS fnc respawnTickets")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_bleedTickets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tryteyker-](offline_stub "User:Tryteyker-") - [c](offline_stub "Special:Contributions/Tryteyker-")
:   Posted on Sep 29, 2014 - 19:58 (UTC)
:   The function calls on the scripted eventhandler (see [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler")) "dominantSideChanged" everytime a sector changes dominant side (this again depending on the value given to the function).

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_bleedTickets&oldid=348045>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.10](offline_stub "Category:Introduced with Arma 3 version 1.10")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Missions](offline_stub "Category:Function Group: Missions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")