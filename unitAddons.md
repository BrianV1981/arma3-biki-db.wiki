From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Returns list with addons the unit belongs to.

Groups:
:   [Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

### Syntax

Syntax:
:   unitAddons className

Parameters:
:   className: [String](String "String") - class name of a unit/vehicle or object

Return Value:
:   [Array](Array "Array") - addon names

### Examples

Example 1:
:   <hint> <str> unitAddons <typeOf> <player>; // ["A3_Characters_F_BLUFOR"]

### Additional Information

See also:
:   [activateAddons](activateAddons "activateAddons")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=unitAddons&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 31, 2014 - 23:38 (UTC)
:   1. From Arma 3 1.14

       <hint> <str> ([<player>] <call> <BIS_fnc_unitAddon>) // same as unitAddons (typeOf player)
    2. To return the addon that a weapon belongs to, use [BIS_fnc_weaponAddon](BIS_fnc_weaponAddon "BIS fnc weaponAddon") instead. E.g.

       (<primaryWeapon> <player> <call> <BIS_fnc_weaponAddon>); // return: "A3_Weapons_F_Rifles_Khaybar"

Retrieved from "<https://community.bistudio.com/wiki?title=unitAddons&oldid=341212>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")