From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Switch streetlamp on/off.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [object, state] call BIS_fnc_switchLamp

Parameters:
:   object: [Object](Object "Object") - street Lamp
:   state: [Boolean](Boolean "Boolean") - true to turn lamp on, false to turn it off

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // switches all lamps off in a radius of 200m
    <private> _lampsIn200m [=](a___b) <nearestObjects> [<player>, ["Lamps_base_F", "PowerLines_base_F", "PowerLines_Small_base_F"], 200];
    { [[_x](Magic_Variables#x), <false>] <call> BIS_fnc_switchLamp; } <forEach> _lampsIn200m;

Example 2:
:   // simulates a damaged street light
    aLamp <spawn> {
    <params> [
    ["_lamp", <objNull>, [<objNull>]]
    ];
    <while> { <player> <distance> _lamp [<](a_less_b) 200 } <do>
    {
    [_lamp, <selectRandom> [<true>, <false>]] <call> BIS_fnc_switchLamp;
    <sleep> 0.1 [+](_) <random> 0.5;
    };
    };

### Additional Information

See also:
:   [switchLight](switchLight "switchLight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_switchLamp&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_switchLamp&oldid=348593>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")