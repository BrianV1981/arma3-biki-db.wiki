From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets custom ammo count in the currently loaded magazine of the specified weapon or muzzle.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   unit setAmmo [weaponOrMuzzle, count]

Parameters:
:   unit: [Object](Object "Object") - gunner or vehicle.
:   weaponOrMuzzle: [String](String "String") - weapon name. Muzzle name in case the weapon has more than one muzzle, e.g. weapon with grenade launcher. See [CfgWeapons](offline_stub "Category:Weapons") for muzzle names
:   count: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Set player's handgun magazine ammo count to 10 rounds:

    <player> setAmmo [<handgunWeapon> <player>, 10];

Example 2:
:   Set player's current weapon magazine ammo count to 1 round:

    <player> setAmmo [<currentWeapon> <player>, 1];

Example 3:
:   If player is a gunner in a vehicle, set current weapon magazine ammo count to 5 rounds:

    <if> (<local> <vehicle> <player>) <then> {
    <vehicle> <player> setAmmo [<currentWeapon> <vehicle> <player>, 5];
    } <else> {
    <hint> "Vehicle must be local to this machine for 'setAmmo' to work";
    };

Example 4:
:   If you try to set more ammo than the magazine can hold, it will be clipped at default magazine capacity:

    <player> setAmmo [<primaryWeapon> <player>, 1000000]; // full mag with default ammo count

Example 5:
:   Some weapons has more than one muzzles:

    _marshall setAmmo ["autocannon_40mm_CTWS", 0];// won't work
    _marshall setAmmo ["HE", 0];// works

### Additional Information

See also:
:   [ammo](ammo "ammo") [setVehicleAmmo](setVehicleAmmo "setVehicleAmmo") [setFuel](setFuel "setFuel") [setHit](setHit "setHit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setAmmo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setAmmo&oldid=369275>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")