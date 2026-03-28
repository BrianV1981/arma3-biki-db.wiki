From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Limits the number of magazines carried by individual unit. Each container (uniform, vest and backpack) can be limited separately or left untouched.
    The function limits the number of magazines of each unique ammo category in respective container. Items like First Aid Kit or Mine Detector are not affected by the function  
      
    Set the minimum and maximum values in an array, for example [0.5,1] will set the magazine count anywhere between 50-100% of default count.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [unit,uniformMags,vestMags,BackpackMags] call BIS_fnc_limitAmmunition

Parameters:
:   unit: [Object](Object "Object")
:   uniformMags: [Array](Array "Array") - (Optional, default [0.4,0.8]) amount of magazines in uniform. Array in form:

    * 0:minMags - Minimum amount of magazines in percent (%)
    * 1:maxMags - Maximum amount of magazines in percent (%)
:   vestMags: [Array](Array "Array") - (Optional, default [0.4,0.8]) amount of magazines in vest. Array in form:

    * 0:minMags - Minimum amount of magazines in percent (%)
    * 1:maxMags - Maximum amount of magazines in percent (%)
:   backpackMags: [Array](Array "Array") - (Optional, default [0.4,0.8]) amount of magazines in backpack. Array in form:

    * 0:minMags - Minimum amount of magazines in percent (%)
    * 1:maxMags - Maximum amount of magazines in percent (%)

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <player> <call> BIS_fnc_limitAmmunition;

Example 2:
:   [<player>,[],[0.5,0.5],[0,1]] <call> BIS_fnc_limitAmmunition;

### Additional Information

See also:
:   [BIS_fnc_limitWeaponItems](BIS_fnc_limitWeaponItems "BIS fnc limitWeaponItems") [BIS_fnc_limitItems](BIS_fnc_limitItems "BIS fnc limitItems")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_limitAmmunition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_limitAmmunition&oldid=349399>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")