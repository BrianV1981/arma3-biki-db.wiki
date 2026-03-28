From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds weapon item, including magazine, directly to the [primaryWeapon](primaryWeapon "primaryWeapon"). This is used for infantry weapons.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unit addPrimaryWeaponItem item

Parameters:
:   unit: [Object](Object "Object")
:   item: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing") or [Boolean](Boolean "Boolean") - **false** is returned if **item** can not be added

### Examples

Example 1:
:   <player> addPrimaryWeaponItem "muzzle_snds_H";

### Additional Information

See also:
:   [addWeaponItem](addWeaponItem "addWeaponItem") [removePrimaryWeaponItem](removePrimaryWeaponItem "removePrimaryWeaponItem") [removeAllPrimaryWeaponItems](removeAllPrimaryWeaponItems "removeAllPrimaryWeaponItems") [addSecondaryWeaponItem](addSecondaryWeaponItem "addSecondaryWeaponItem") [addHandgunItem](addHandgunItem "addHandgunItem") [addBinocularItem](addBinocularItem "addBinocularItem") [weaponsItems](weaponsItems "weaponsItems") [handgunItems](handgunItems "handgunItems") [primaryWeaponItems](primaryWeaponItems "primaryWeaponItems") [secondaryWeaponItems](secondaryWeaponItems "secondaryWeaponItems") [binocularItems](binocularItems "binocularItems")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addPrimaryWeaponItem&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-06-22 - 23:08 (UTC)

[SilentSpike](offline_stub "User:SilentSpike")
:   If the item being added is not supported by the unit's weapon then the command will simply fail silently. The item is also **not** added to the unit's inventory in such a case.

Retrieved from "<https://community.bistudio.com/wiki?title=addPrimaryWeaponItem&oldid=347500>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")