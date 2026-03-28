From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates ambient airplanes fly-by near airports around the [player](player "player"). It will automatically get classes from <configFile> [>>](config_greater_greater_name) "CfgVehicles" on all planes that have "ambientType" attribute > 0.

Execution:
:   [call](call "call")

Multiplayer:
:   Since this function uses [player](player "player") and its effect is [global](Multiplayer_Scripting#Locality "Multiplayer Scripting"),
    this can only be used in singleplayer or executed locally on a player, usually the group leader.

Groups:
:   [Ambient](offline_stub "Category:Function Group: Ambient")

### Syntax

Syntax:
:   [quantity, areaRadius, dirStep] call BIS_fnc_ambientPlanes

Parameters:
:   quantity: [Number](Number "Number") - (Optional, default 5)
:   areaRadius: [Number](Number "Number") - (Optional, default 10000) area radius around airports where planes can spawn/fly
:   dirStep: [Number](Number "Number") - (Optional, default 30)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [] <call> BIS_fnc_ambientPlanes;

Example 2:
:   [30, 3000] <call> BIS_fnc_ambientPlanes;

### Additional Information

See also:
:   [createUnit](createUnit "createUnit") [createVehicle](createVehicle "createVehicle") [BIS_fnc_spawnGroup](BIS_fnc_spawnGroup "BIS fnc spawnGroup")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ambientPlanes&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ambientPlanes&oldid=378072>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Ambient](offline_stub "Category:Function Group: Ambient")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")