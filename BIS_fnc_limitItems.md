From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Keeps or removes unit's items (including NVGs and binocular/designator) based on probability user sets.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [unit, chanceNVG, chanceBino, chanceGPS, chanceMap, chanceRadio, chanceCompass, chanceWatch] call BIS_fnc_limitItems

Parameters:
:   unit: [Object](Object "Object")
:   chanceNVG: [Number](Number "Number") - (Optional, default 50) chance to keep NVGs in % (range 0..100)

    * 0 = NVGs are always removed
    * 100 = NVGs are always kept
:   chanceBino: [Number](Number "Number") - (Optional, default 50) chance to keep binoculars in %
:   chanceGPS: [Number](Number "Number") - (Optional, default 50) chance to keep GPS in %
:   chanceMap: [Number](Number "Number") - (Optional, default 50) chance to keep Map in %
:   chanceRadio: [Number](Number "Number") - (Optional, default 50) chance to keep radio in %
:   chanceCompass: [Number](Number "Number") - (Optional, default 50) chance to keep compass in %
:   chanceWatch: [Number](Number "Number") - (Optional, default 50) chance to keep watch in %

Return Value:
:   [Boolean](Boolean "Boolean") - always [true](true "true")

### Examples

Example 1:
:   <player> <call> BIS_fnc_limitItems;

Example 2:
:   [<player>, 0, 15, 30, 45, 60, 75, 90] <call> BIS_fnc_limitItems;

### Additional Information

See also:
:   [BIS_fnc_limitWeaponItems](BIS_fnc_limitWeaponItems "BIS fnc limitWeaponItems") [BIS_fnc_limitAmmunition](BIS_fnc_limitAmmunition "BIS fnc limitAmmunition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_limitItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_limitItems&oldid=347985>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")