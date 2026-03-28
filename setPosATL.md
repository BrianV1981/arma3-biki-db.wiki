From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.03") [1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the position of an object relative to the terrain.

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   object setPosATL pos

Parameters:
:   object: [Object](Object "Object")
:   pos: [PositionATL](Position#PositionATL "Position")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setPosATL [<getPosATL> <player> <select> 0, (<getPosATL> <player> <select> 1) <-> 10, <getPosATL> <player> <select> 2];

### Additional Information

See also:
:   [getPosATL](getPosATL "getPosATL") [getPos](getPos "getPos") [getPosASL](getPosASL "getPosASL") [setPos](setPos "setPos") [setPosASL](setPosASL "setPosASL")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setPosATL&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Nov 11, 2014 - 20:39 (UTC)
:   If you plan on creating bases through script, setPosATL and [getPosATL](getPosATL "getPosATL") will be your friends. Other commands like [getPos](getPos "getPos") or [getPosASL](getPosASL "getPosASL") **will** return the position relative to any objects that are underneath / to the terrain.
    I wrote a base building helper script and through multiple tests, I have found that [getPosATL](getPosATL "getPosATL") is the absolute best way to get position for objects that are over land.

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Sep 30, 2022 - 04:03 (UTC)
:   As of **Verson 2.10**, if you use **setPosX** commands on a remote unit within a vehicle, the unit will remain in the vehicle. In order to avoid this, **remoteExec** the command to the remote client.

    <if> [!](__a)(<isNull> <objectParent> _unit) <then> {
    [_unit, [0,0,0]] <remoteExec> ["setPosATL", _unit];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setPosATL&oldid=377533>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.03](offline_stub "Category:Introduced with Arma 2 version 1.03")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")