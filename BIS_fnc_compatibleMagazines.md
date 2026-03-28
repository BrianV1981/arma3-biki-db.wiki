From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

Hover & click on the images for description

### Description

Description:
:   🕖

    This information is **obsolete** as of Arma 3 v2.10. Reason:
    Use [compatibleMagazines](compatibleMagazines "compatibleMagazines") instead.

    Gets all compatible magazines for selected weapons. Function looks both for magazines listed in magazines array and compatible magazineWells.

Execution:
:   [call](call "call")

Groups:
:   [Weapons](offline_stub "Category:Function Group: Weapons")

### Syntax

Syntax:
:   [weapon, returnHidden] call BIS_fnc_compatibleMagazines

Parameters:
:   weapon: [String](String "String") - weapon's classname
:   returnHidden: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to also return magazines with scope 1

Return Value:
:   [Array](Array "Array") - array of magazine classes

### Examples

Example 1:
:   ["arifle_mx_f"] <call> BIS_fnc_compatibleMagazines;

### Additional Information

See also:
:   [currentMagazine](currentMagazine "currentMagazine") [currentWeapon](currentWeapon "currentWeapon") [compatibleMagazines](compatibleMagazines "compatibleMagazines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_compatibleMagazines&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on Sep 01, 2020 - 18:59 (UTC)
:   This function returns all magazines in lower case.  
    Example:

    <currentMagazine> <player>; // "30Rnd_762x39_AK12_Mag_F"
    <currentWeapon> <player> <call> BIS_fnc_compatibleMagazines; // ["30rnd_762x39_ak12_mag_f", ...]
    <currentMagazine> <player> <in> (<currentWeapon> <player> <call> BIS_fnc_compatibleMagazines); // never works
    <toLowerANSI> <currentMagazine> <player> <in> (<currentWeapon> <player> <call> BIS_fnc_compatibleMagazines); // works

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_compatibleMagazines&oldid=348182>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Weapons](offline_stub "Category:Function Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")