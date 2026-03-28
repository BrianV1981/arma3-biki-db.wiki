From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns array with all items assigned to the [primaryWeapon](primaryWeapon "primaryWeapon") except magazines. Use [primaryWeaponMagazine](primaryWeaponMagazine "primaryWeaponMagazine") command for the latter. This command is used for infantry weapons only.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   primaryWeaponItems unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - [silencer, laserpointer/flashlight, optics, bipod]

### Examples

Example 1:
:   primaryWeaponItems <player>;
    /*
    [
    "muzzle_snds_H", // silencer
    "acc_pointer_IR", // laser
    "optic_Aco", // optics
    "bipod_01_F_blk" // bipod
    ]
    */

### Additional Information

See also:
:   [addPrimaryWeaponItem](addPrimaryWeaponItem "addPrimaryWeaponItem") [removePrimaryWeaponItem](removePrimaryWeaponItem "removePrimaryWeaponItem") [removeAllPrimaryWeaponItems](removeAllPrimaryWeaponItems "removeAllPrimaryWeaponItems") [weaponAccessories](weaponAccessories "weaponAccessories") [weaponAccessoriesCargo](weaponAccessoriesCargo "weaponAccessoriesCargo") [handgunItems](handgunItems "handgunItems") [binocularItems](binocularItems "binocularItems") [secondaryWeaponItems](secondaryWeaponItems "secondaryWeaponItems") [weaponsItems](weaponsItems "weaponsItems") [weaponsItemsCargo](weaponsItemsCargo "weaponsItemsCargo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=primaryWeaponItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=primaryWeaponItems&oldid=347497>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")