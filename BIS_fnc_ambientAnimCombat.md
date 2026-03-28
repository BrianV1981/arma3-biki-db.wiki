From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Play set of ambient animations on given unit AND allows the unit to leave the ambient state and engage enemy or move away.

    ⓘ

    Animations can be cancelled using _unit <call> BIS_fnc_ambientAnim__terminate.

Execution:
:   [call](call "call")

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   [unit, animationSet, equipmentLevel, condition, behaviour] call BIS_fnc_ambientAnimCombat

Parameters:
:   unit: [Object](Object "Object") - unit where the animations will be played
:   animationSet: [String](String "String") - (Optional, default "STAND") the animation set to play. Possible values are:

    * "STAND"
    * "STAND_IA"
    * "SIT_LOW"
    * "KNEEL"
    * "LEAN"
    * "WATCH"
    * "WATCH1"
    * "WATCH2"
:   equipmentLevel: [String](String "String") - (Optional, default "RANDOM") the equipment level of the unit. Possible values are:

    * "NONE"
    * "LIGHT"
    * "MEDIUM"
    * "FULL"
    * "ASIS"
    * "RANDOM"
:   condition: [Code](Code "Code") or [String](String "String") - (Optional, default { <false> }) condition that if true frees the unit from the animation loop
:   behaviour: [String](String "String") - (Optional, default "COMBAT") behaviour the unit should go to, when freed. Default "COMBAT"

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_unit, "STAND", "FULL", { (<player> <distance> [_this](Magic_Variables#this)) [<](a_less_b) 5 }] <call> BIS_fnc_ambientAnimCombat;

### Additional Information

See also:
:   [BIS_fnc_ambientAnim](BIS_fnc_ambientAnim "BIS fnc ambientAnim")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnimCombat&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ambientAnimCombat&oldid=349315>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")