From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56") [1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Destroys building in given area based on input seed.

Execution:
:   [call](call "call")

Groups:
:   [Environment](offline_stub "Category:Function Group: Environment")

### Syntax

Syntax:
:   [position, *areaSize*, *seed*, *blacklist*] call BIS_fnc_destroyCity

Parameters:
:   position: [Object](Object "Object"), [String](String "String") or [Position](Position "Position") - center of the area:

    * [Object](Object "Object") - position of the object will be used
    * [String](String "String") - marker name
    * [Position](Position "Position")
:   areaSize: [Number](Number "Number") - (Optional, default 1000) area radius
:   seed: [Number](Number "Number") - (Optional, default 1138) destruction's random seed
:   blacklist: [Array](Array "Array") - (Optional, default []) array of spared buildings

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when completed

### Examples

Example 1:
:   ["destroyBase", 500, 42, [ourHouseInTheMiddleOfTheStreet]] <call> BIS_fnc_destroyCity;

### Additional Information

See also:
:   [setDamage](setDamage "setDamage") [nearestBuilding](nearestBuilding "nearestBuilding") [buildingPos](buildingPos "buildingPos")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_destroyCity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_destroyCity&oldid=349509>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Environment](offline_stub "Category:Function Group: Environment")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")