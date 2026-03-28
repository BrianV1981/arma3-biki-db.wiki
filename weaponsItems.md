From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

Hover & click on the images for description

### Description

Description:
:   [![Weaponsitems.jpg](/wikidata/images/thumb/6/6a/Weaponsitems.jpg/150px-Weaponsitems.jpg)](offline_stub)

    Returns an array with subarrays contains class names and also names of connected items of all the vehicle's weapons.

    ⓘ

    This command can return weapon magazine(s) if any are present. Or an empty array if weapon is stored without a magazine in it.

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22") it is possible to query weapon holders and ammo crates with this command.  
      If the argument is a vehicle, the command will return vehicle's weapons.  
      If the argument is a container, the command will act identical to [weaponsItemsCargo](weaponsItemsCargo "weaponsItemsCargo").
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") the returned array always contains secondary muzzle magazine info and consistent with [getUnitLoadout](getUnitLoadout "getUnitLoadout") format for weapon items.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") the returned array can contains binocular weapon items.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   weaponsItems vehicle

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") of weapon items, format [weapon, muzzle, flashlight, optics, [magazine, ammo], [magazine, ammo], bipod]:

    * weapon: [String](String "String")
    * muzzle: [String](String "String")
    * flashlight: [String](String "String")
    * optics: [String](String "String")
    * [primaryMagazine, primaryAmmo]: [Array](Array "Array") - could be empty
    * [secondaryMagazine, secondaryAmmo]: [Array](Array "Array") - could be empty
    * bipod: [String](String "String")

    ⚠

    The weapons are listed in the order they were taken by the unit, with the most recent at the bottom of the array, e.g do **not** assume the first item is always the primary weapon.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   weaponsItems [vehicle, extended]

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle
:   extended: [Boolean](Boolean "Boolean") - [true](true "true") to include muzzle information

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") (see above) in format [weapon, muzzle, flashlight, optics, [magazine, ammo, muzzle, maxammo], [magazine, ammo, muzzle, maxammo], bipod]

### Examples

Example 1:
:   <hint> <str> weaponsItems <player>;
    // returns e.g
    /*
    [
    ["arifle_MX_ACO_pointer_F", "muzzle_snds_H", "acc_pointer_IR", "optic_Aco", ["30Rnd_65x39_caseless_mag", 30], [], "bipod_01_F_blk"],
    ["launch_NLAW_F", "", "", "", ["NLAW_F", 1], [], ""],
    ["hgun_P07_F", "muzzle_snds_L", "", "", ["16Rnd_9x21_Mag", 11], [], ""]
    ]
    // a loaded underbarrel grenade launcher can look like this:
    [
    ["arifle_MX_GL_F", "muzzle_snds_H", "acc_pointer_IR", "optic_Aco", ["30Rnd_65x39_caseless_mag", 30], ["1Rnd_HE_Grenade_shell", 1], ""]
    ]
    */

Example 2:
:   <hint> <str> weaponsItems <vehicle> <player>;
    // returns e.g
    /*
    [
    ["gatling_30mm", "", "", "", ["250Rnd_30mm_HE_shells", 250], [], ""],
    ["missiles_SCALPEL", "", "", "", ["8Rnd_LG_scalpel", 8], [], ""],
    ["rockets_Skyfire", "", "", "", ["38Rnd_80mm_rockets", 38], [], ""]
    ]
    */

### Additional Information

See also:
:   [weaponsItemsCargo](weaponsItemsCargo "weaponsItemsCargo") [primaryWeaponItems](primaryWeaponItems "primaryWeaponItems") [secondaryWeaponItems](secondaryWeaponItems "secondaryWeaponItems") [handgunItems](handgunItems "handgunItems") [addPrimaryWeaponItem](addPrimaryWeaponItem "addPrimaryWeaponItem") [addSecondaryWeaponItem](addSecondaryWeaponItem "addSecondaryWeaponItem") [addHandgunItem](addHandgunItem "addHandgunItem") [primaryWeapon](primaryWeapon "primaryWeapon") [secondaryWeapon](secondaryWeapon "secondaryWeapon") [handgunWeapon](handgunWeapon "handgunWeapon") [binocular](binocular "binocular") [weaponAccessories](weaponAccessories "weaponAccessories") [addWeaponWithAttachmentsCargoGlobal](addWeaponWithAttachmentsCargoGlobal "addWeaponWithAttachmentsCargoGlobal") [BIS_fnc_weaponComponents](BIS_fnc_weaponComponents "BIS fnc weaponComponents") [weaponState](weaponState "weaponState")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponsItems&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=weaponsItems&oldid=369242>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")