From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.38") [1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a weapon item to the specified weapon. The item can be weapon magazine, in which case the amount of ammo and target muzzle could also be specified. Since Arma 3 2.22 it is possible to add a magazine directly into a 'Throw' muzzle provided it is configured with `keepInInventory = 0;`. To remove such magazine see [removeWeaponItem](removeWeaponItem "removeWeaponItem").

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unit addWeaponItem [weaponName, itemName, instant]

Parameters:
:   unit: [Object](Object "Object")
:   weaponName: [String](String "String") - name of the weapon to add magazine to
:   itemName: [String](String "String") - class name of the item to add (if magazine, muzzle will be autodetected)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
:   instant: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to skip animation

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   unit addWeaponItem [weaponName, [itemName, ammoCount, muzzleName], instant]

Parameters:
:   unit: [Object](Object "Object")
:   weaponName: [String](String "String") - name of the weapon to add magazine to
:   itemName: [String](String "String") - class name of the item to add (if magazine, muzzle will be autodetected unless specified)
:   ammoCount: [Number](Number "Number") - (Optional) optional amount of ammo in magazine
:   muzzleName: [String](String "String") - (Optional) optional target muzzle to add magazine to

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
:   instant: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to skip animation

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> addWeaponItem ["arifle_MX_GL_ACO_F", "1Rnd_HE_Grenade_shell"];

Example 2:
:   <player> addWeaponItem ["arifle_MX_GL_ACO_F", ["1Rnd_HE_Grenade_shell", 1, "GL_3GL_F"]];

Example 3:
:   <player> addWeaponItem ["LaserDesignator", "LaserBatteries"];

### Additional Information

See also:
:   [removeWeaponItem](removeWeaponItem "removeWeaponItem") [addPrimaryWeaponItem](addPrimaryWeaponItem "addPrimaryWeaponItem") [addSecondaryWeaponItem](addSecondaryWeaponItem "addSecondaryWeaponItem") [addHandgunItem](addHandgunItem "addHandgunItem") [addBinocularItem](addBinocularItem "addBinocularItem") [weaponsItems](weaponsItems "weaponsItems") [handgunItems](handgunItems "handgunItems") [primaryWeaponItems](primaryWeaponItems "primaryWeaponItems") [secondaryWeaponItems](secondaryWeaponItems "secondaryWeaponItems") [binocularItems](binocularItems "binocularItems") [removePrimaryWeaponItem](removePrimaryWeaponItem "removePrimaryWeaponItem") [removeSecondaryWeaponItem](removeSecondaryWeaponItem "removeSecondaryWeaponItem") [removeHandgunItem](removeHandgunItem "removeHandgunItem") [removeBinocularItem](removeBinocularItem "removeBinocularItem")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addWeaponItem&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addWeaponItem&oldid=376456>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.38](offline_stub "Category:Introduced with Arma 3 version 1.38")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")