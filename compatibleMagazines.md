From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns all magazines that can be loaded in the given weapon or all magazines containing the provided ammo. No compatible magazines are returned for submunition or missiles.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   compatibleMagazines weaponOrAmmo

Parameters:
:   weaponOrAmmo: [String](String "String") - weapon class name or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") ammo class name

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - all magazines that can be loaded in **any muzzle** of the given weapon or magazines containing given ammo.

### Alternative Syntax

Syntax:
:   compatibleMagazines [weapon, muzzle]

Parameters:
:   weapon: [String](String "String") - weapon class name
:   muzzle: [String](String "String") - muzzle name ("this" is supported for primary muzzle)

Return Value:
:   [Array](Array "Array") of [Strings](String "String") - all magazines that can be loaded in the given muzzle of the given weapon.

### Examples

Example 1:
:   compatibleMagazines "arifle_Katiba_GL_F";

Example 2:
:   compatibleMagazines ["arifle_Katiba_GL_F", "this"];

Example 3:
:   compatibleMagazines ["arifle_Katiba_GL_F", "EGLM"];

Example 4:
:   compatibleMagazines "B_65x39_Caseless_green"; // ["30Rnd_65x39_caseless_green", "30Rnd_65x39_caseless_green_mag_Tracer"]

### Additional Information

See also:
:   [compatibleWeapons](compatibleWeapons "compatibleWeapons") [compatibleItems](compatibleItems "compatibleItems") [BIS_fnc_compatibleMagazines](BIS_fnc_compatibleMagazines "BIS fnc compatibleMagazines") [canAdd](canAdd "canAdd")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=compatibleMagazines&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=compatibleMagazines&oldid=376900>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")