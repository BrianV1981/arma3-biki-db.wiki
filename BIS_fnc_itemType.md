From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.08") [1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")

Hover & click on the images for description

### Description

Description:
:   ⚠

    Be very careful with this function as certain mods modify the categories making this function unreliable!

    Returns item category and type.

    | Weapon / VehicleWeapon | VehicleWeapon | Item | Equipment | Magazine | Mine |
    | --- | --- | --- | --- | --- | --- |
    | * AssaultRifle * BombLauncher * Cannon * GrenadeLauncher * Handgun * Launcher * MachineGun * Magazine * MissileLauncher * Mortar * RocketLauncher * Shotgun * Throw * Rifle * SubmachineGun * SniperRifle | * Horn * CounterMeasuresLauncher * LaserDesignator | * AccessoryMuzzle * AccessoryPointer * AccessorySights * AccessoryBipod * Binocular * Compass * FirstAidKit * GPS * LaserDesignator * Map * Medikit * MineDetector * NVGoggles * Radio * Toolkit * UAVTerminal * VehicleWeapon * Unknown * UnknownEquipment * UnknownWeapon * Watch | * Glasses * Headgear * Vest * Uniform * Backpack | * Artillery * Bullet * CounterMeasures * Flare * Grenade * Laser * Missile * Rocket * Shell * ShotgunShell * SmokeShell * UnknownMagazine | * Mine * MineBounding * MineDirectional |

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   weaponClass call BIS_fnc_itemType

Parameters:
:   weaponClass: [String](String "String") - weapon's class name

Return Value:
:   [Array](Array "Array") of [Strings](String "String") format [category, type]

### Examples

Example 1:
:   "arifle_MX_pointer_F" <call> BIS_fnc_itemType;

### Additional Information

See also:
:   [currentWeapon](currentWeapon "currentWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_itemType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on May 14, 2017 - 19:03 (UTC)
:   More detailed description about some specific Weapons and Vehicle Weapons:

    | Weapon | Description |
    | --- | --- |
    | GrenadeLauncher | Underbarrel and HGLs. |
    | BombLauncher | Aircraft bomb throw weapons. |
    | MissileLauncher | Guided missile weapons (alike Titan series). |
    | RocketLauncher | Non-guided missile weapons (alike RPG32). |
    | Cannon | Main vehicle turret (alike tank cannon). |
    | Throw | Throw-like weapons (grenade weapon, melee weapons from mods, etc). |

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_itemType&oldid=378153>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")