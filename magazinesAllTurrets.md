From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns all magazines (including empty) from all vehicle turrets (including driver turret [-1]) and their ammo counts. Since Arma 3 v2.08.148327 it is possible to exclude person turrets from returned results.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   magazinesAllTurrets vehicle

Parameters:
:   vehicle: [Object](Object "Object") - vehicle with turrets

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [className, turretPath, ammoCount, id, creator]

    * className: [String](String "String") - magazine class name
    * turretPath: [Turret Path](Turret_Path "Turret Path")
    * ammoCount: [Number](Number "Number") - how many rounds left in the magazine
    * id: [Number](Number "Number") - id of the magazine object. The number starts at 10,000,000. This gives it about 6,700,000 possible ids before the number starts losing precision and cannot be used in scripts.
    * creator: [Number](Number "Number") - [owner](owner "owner") / [clientOwner](clientOwner "clientOwner") of the PC that created the object

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Alternative Syntax

Syntax:
:   magazinesAllTurrets [vehicle, excludePersonTurrets]

Parameters:
:   vehicle: [Object](Object "Object") - vehicle with turrets
:   excludePersonTurrets: [Boolean](Boolean "Boolean") - when [true](true "true") only vehicle's turrets are queried

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [className, turretPath, ammoCount, id, creator]

    * className: [String](String "String") - magazine class name
    * turretPath: [Turret Path](Turret_Path "Turret Path")
    * ammoCount: [Number](Number "Number") - how many rounds left in the magazine
    * id: [Number](Number "Number") - id of the magazine object. The number starts at 10,000,000. This gives it about 6,700,000 possible ids before the number starts losing precision and cannot be used in scripts.
    * creator: [Number](Number "Number") - [owner](owner "owner") / [clientOwner](clientOwner "clientOwner") of the PC that created the object

### Examples

Example 1:
:   _mags [=](a___b) magazinesAllTurrets <vehicle> <player>;

Example 2:
:   _mags [=](a___b) magazinesAllTurrets [<vehicle> <player>, <true>];

### Additional Information

See also:
:   [magazinesTurret](magazinesTurret "magazinesTurret") [allTurrets](allTurrets "allTurrets") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [removeMagazinesTurret](removeMagazinesTurret "removeMagazinesTurret") [removeMagazineTurret](removeMagazineTurret "removeMagazineTurret") [weaponsTurret](weaponsTurret "weaponsTurret") [loadMagazine](loadMagazine "loadMagazine") [magazines](magazines "magazines") [magazinesDetail](magazinesDetail "magazinesDetail") [magazinesAmmo](magazinesAmmo "magazinesAmmo") [magazinesAmmoFull](magazinesAmmoFull "magazinesAmmoFull") [addWeaponTurret](addWeaponTurret "addWeaponTurret") [removeWeaponTurret](removeWeaponTurret "removeWeaponTurret") [turretLocal](turretLocal "turretLocal") [getPylonMagazines](getPylonMagazines "getPylonMagazines") [ammoOnPylon](ammoOnPylon "ammoOnPylon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=magazinesAllTurrets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=magazinesAllTurrets&oldid=377649>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")