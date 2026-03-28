From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")

Hover & click on the images for description

### Description

Description:
:   Returns an array with subarrays contains class names and also names of connected items of all the vehicle's cargo weapons in [weaponsItems](weaponsItems "weaponsItems") format. If weapon has no magazine, an empty array [] is returned instead of magazine info. If the argument is a vehicle with weapons, vehicles cargo is searched, unlike with [weaponsItems](weaponsItems "weaponsItems") command, which will return vehicle's weapons instead.

    ⓘ

    Since Arma 3 v1.96 the returned array always contains secondary muzzle magazine info and is consistent with [getUnitLoadout](getUnitLoadout "getUnitLoadout") format for weapon items.

Groups:
:   [Containers](offline_stub "Category:Command Group: Containers")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   weaponsItemsCargo vehicle

Parameters:
:   vehicle: [Object](Object "Object") ammobox or vehicle

Return Value:
:   [Array](Array "Array") - see [weaponsItems](weaponsItems "weaponsItems")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   weaponsItemsCargo [vehicle, extended]

Parameters:
:   vehicle: [Object](Object "Object") - ammobox or vehicle
:   extended: [Boolean](Boolean "Boolean") - [true](true "true") to include muzzle information

Return Value:
:   [Array](Array "Array") - see [weaponsItems](weaponsItems "weaponsItems")

### Examples

Example 1:
:   weaponsItemsCargo <vehicle> <player>;

Example 2:
:   weaponsItemsCargo _weaponholder;

### Additional Information

See also:
:   [weaponsItems](weaponsItems "weaponsItems") [primaryWeaponItems](primaryWeaponItems "primaryWeaponItems") [secondaryWeaponItems](secondaryWeaponItems "secondaryWeaponItems") [handgunItems](handgunItems "handgunItems") [addPrimaryWeaponItem](addPrimaryWeaponItem "addPrimaryWeaponItem") [addSecondaryWeaponItem](addSecondaryWeaponItem "addSecondaryWeaponItem") [addHandgunItem](addHandgunItem "addHandgunItem") [primaryWeapon](primaryWeapon "primaryWeapon") [secondaryWeapon](secondaryWeapon "secondaryWeapon") [handgunWeapon](handgunWeapon "handgunWeapon") [weaponAccessories](weaponAccessories "weaponAccessories") [weaponAccessoriesCargo](weaponAccessoriesCargo "weaponAccessoriesCargo") [addWeaponWithAttachmentsCargoGlobal](addWeaponWithAttachmentsCargoGlobal "addWeaponWithAttachmentsCargoGlobal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponsItemsCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=weaponsItemsCargo&oldid=378085>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.22](offline_stub "Category:Introduced with Arma 3 version 1.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Containers](offline_stub "Category:Command Group: Containers")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")