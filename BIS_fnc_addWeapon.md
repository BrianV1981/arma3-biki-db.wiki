From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Adds a weapon to the specified unit, with magazine classnames taken from the weapon's config (in [CfgWeapons](offline_stub "Category:Weapons")).
    This function does not remove magazines nor weapons prior to adding the new weapon, so that still has to be done manually.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")[Weapons](offline_stub "Category:Function Group: Weapons")

### Syntax

Syntax:
:   [unit, weaponClassName, quantity, type] call BIS_fnc_addWeapon

Parameters:
:   unit: [Object](Object "Object") - unit to add weapon to.
:   weaponClassName: [String](String "String") - weapon Classname (found in [CfgWeapons](offline_stub "Category:Weapons")).
:   quantity: [Number](Number "Number") - amount of magazines.
:   type: [Number](Number "Number") or [String](String "String") - (Optional, default 0)

    * [Number](Number "Number") - Index of magazine name that should be used - found in `magazines = {}` array.
    * [String](String "String") - Magazine name to be used.

Return Value:
:   [String](String "String") - primary**(!)** muzzle name of weapon.

### Examples

Example 1:
:   Add 6 dual-purpose magazines and the underwater gun to the player:

    [<player>, "arifle_SDAR_F", 6] <call> BIS_fnc_addWeapon;

Example 2:
:   Adds 2 × 30 Rnd Stanag Tracer (Red) magazines to bluforUnit, with an Mk20_F:

    [bluforUnit, "arifle_Mk20_F", 2, 1] <call> BIS_fnc_addWeapon;

Example 3:
:   Alternative syntax of second example, with magazine name written out:

    [bluforUnit, "arifle_Mk20_F", 2, "30Rnd_556x45_Stanag_Tracer_red"] <call> BIS_fnc_addWeapon;

### Additional Information

See also:
:   [addWeapon](addWeapon "addWeapon") [selectWeapon](selectWeapon "selectWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addWeapon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tryteyker-](offline_stub "User:Tryteyker-") - [c](offline_stub "Special:Contributions/Tryteyker-")
:   Posted on Sep 29, 2014 - 18:13 (UTC)
:   This function only returns the primary muzzle name of a gun. For more info on how to select guns' secondary muzzle names (like an underhand grenade launcher), view the notes on [selectWeapon](selectWeapon "selectWeapon").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addWeapon&oldid=349361>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")
* [Function Group: Weapons](offline_stub "Category:Function Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")