From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56") [1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Show a 4-directions indicator.  
    Indicator GUI layer is 17, its [Display](Display "Display") is accessible with <uiNamespace> <getVariable> "BIS_RscMissionScreen_dirIndicator".  
    Can be reexecuted to change its colour, but once executed this function **cannot** be halted until *origin*'s death.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [origin, target, color, sizeCoef] call BIS_fnc_dirIndicator

Parameters:
:   origin: [Object](Object "Object") - origin, usually [player](player "player")
:   target: [Code](Code "Code"), [String](String "String"), [Object](Object "Object") or [Array](Array "Array") format [Position](Position "Position") - to which indicator points to:

    * [Code](Code "Code") - code result must be [Object](Object "Object") or [Position](Position "Position")
    * [String](String "String") - [missionNamespace](missionNamespace "missionNamespace") variable name
    * [Object](Object "Object") - any object
    * [Array](Array "Array") format [Position](Position "Position") - any position
:   color: [Array](Array "Array") format [Color (RGBA)](Color "Color") - (Optional, default [0.424,0.651,0.247,1] (Arma 2 green))
:   sizeCoef: [Number](Number "Number") - (Optional, default 0.1045752 (command bar height)) size coefficient

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

### Examples

Example 1:
:   [<player>, TheBoss, [0.706, 0.0745, 0.0196, 1]] <call> BIS_fnc_dirIndicator;

### Additional Information

See also:
:   [getRelDir](getRelDir "getRelDir")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_dirIndicator&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_dirIndicator&oldid=329960>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")