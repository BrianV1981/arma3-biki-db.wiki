From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   Returns all compatible weapons for given weapon item, weapon magazine or weapon slot.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   compatibleWeapons name

Parameters:
:   name: [String](String "String") - weapon item (see [compatibleItems](compatibleItems "compatibleItems")), weapon magazine (see [compatibleMagazines](compatibleMagazines "compatibleMagazines")) or weapon slot (defined under **WeaponSlotsInfo** class in weapon config), for example:

    * "CowsSlot" for optics
    * "MuzzleSlot" for silencers
    * "PointerSlot" for laser pointers and flashlights
    * "UnderBarrelSlot" for bipods

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format:

    * [weapon, slot] - for weapon items
    * [weapon, muzzle] - for weapon magazines (primary muzzle returned as "this")
    * [weapon, slot] - for weapon slot

### Examples

Example 1:
:   compatibleWeapons "LaserBatteries"; // [["Laserdesignator_pilotCamera","this"],["Laserdesignator_mounted","this"],...]

Example 2:
:   compatibleWeapons "PointerSlot"; // [["arifle_MX_ACO_pointer_F","PointerSlot"],["arifle_TRG21_F","PointerSlot"],...]

Example 3:
:   compatibleWeapons "1Rnd_HE_Grenade_shell"; // [["arifle_Katiba_GL_F","EGLM"],["arifle_Katiba_GL_ACO_F","EGLM"],...]

Example 4:
:   compatibleWeapons "bipod_01_F_blk"; // [["arifle_MX_ACO_pointer_F","UnderBarrelSlot"],["arifle_MX_F","UnderBarrelSlot"],...]

### Additional Information

See also:
:   [compatibleItems](compatibleItems "compatibleItems") [compatibleMagazines](compatibleMagazines "compatibleMagazines") [BIS_fnc_compatibleItems](BIS_fnc_compatibleItems "BIS fnc compatibleItems") [canAdd](canAdd "canAdd")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=compatibleWeapons&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=compatibleWeapons&oldid=376865>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")