From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets reloading **phase** on the given weapon's current ammo round.

    ⚠

    This command does **not** change a weapon's (e.g soldier's rifle) *magazine* reloading time but changes **the ammo reloading state** before the next round is shot.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   vehicle setWeaponReloadingTime [gunner, muzzleName, reloadTime]

Parameters:
:   vehicle: [Object](Object "Object")
:   gunner: [Object](Object "Object") - alive and able gunner operating the targeted turret
:   muzzleName: [String](String "String") - turret's muzzle
:   reloadTime: [Number](Number "Number") - in range 0..1 where 0: reload complete, 1: reload started

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if given weapon is found

### Examples

Example 1:
:   _success [=](a___b) _vehicle setWeaponReloadingTime [<gunner> <vehicle> <player>, <currentMuzzle> <gunner> <vehicle> <player>, 0.5];

Example 2:
:   Boost RPM:

    unit <addEventHandler> ["Fired", {
    [_this](Magic_Variables#this) [#](a_hash_b) 0 setWeaponReloadingTime [[_this](Magic_Variables#this) [#](a_hash_b) 0, [_this](Magic_Variables#this) [#](a_hash_b) 2, 1[/](a___b)3];
    }];

### Additional Information

See also:
:   [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime") [weapons](weapons "weapons") [magazines](magazines "magazines") [selectWeapon](selectWeapon "selectWeapon") [loadMagazine](loadMagazine "loadMagazine") [weaponState](weaponState "weaponState") [reload](reload "reload")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWeaponReloadingTime&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 15, 2012 - 00:00 (UTC)
:   The description is confusing to me. What the command essential does is to set the reloading state/time of the given weapon. For example you can fire a missile, and make the weapon available to fire again instantly if you apply 0.
    Or you can delay or stop the reload event indefinitely. The 0-1 range is a percentage - the reload time is taken from the weapons's config value (either reloadTime or magazineReloadTime - not sure). The effect is one time only each - it does not modify the weapon's general reload time.  
      
    Works also for infantry weapons - probably useful weapons with longer reload time like sniper weapons or launchers:
    player setWeaponReloadingTime [player,currentWeapon player,0];
    No idea what's point of the return value.

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on May 14, 2017 - 00:00 (UTC)
:   Note that **setWeaponReloadingTime** is only having effect on a current weapon state (loaded projectile) so since the projectile is fired the next one will be reverted to a weapon config defaults. To keep the fire rate speed changed over time, use this code:

    <player> <addEventHandler> ["FiredMan", {
    <params> ["", "_weapon", "_muzzle"];
    <private> _type [=](a___b) _weapon <call> <BIS_fnc_itemType>;
    <private> [_time](Magic_Variables#time) [=](a___b) -1;
    <switch> (_type <select> 1) <do> {
    <case> "SniperRifle" [:](a___b) {[_time](Magic_Variables#time) [=](a___b) 0.5};
    <case> "AssaultRifle" [:](a___b) {};
    <case> "Handgun" [:](a___b) {};
    <case> "Rifle" [:](a___b) {};
    <case> "SubmachineGun" [:](a___b) {};
    <case> "MachineGun" [:](a___b) {};
    <case> "Mortar" [:](a___b) {};
    <case> "GrenadeLauncher" [:](a___b) {};
    <case> "BombLauncher" [:](a___b) {};
    <case> "MissileLauncher" [:](a___b) {};
    <case> "RocketLauncher" [:](a___b) {};
    <case> "Cannon" [:](a___b) {};
    <case> "Throw" [:](a___b) {};
    };
    <if> ([_time](Magic_Variables#time) <isEqualTo> -1) <exitWith> {};
    (<vehicle> <player>) setWeaponReloadingTime [(<vehicle> <player>), _muzzle, [_time](Magic_Variables#time)];
    }];

    This [Event Handler](Arma_3__Event_Handlers "Arma 3: Event Handlers") makes the gun of specific type shoot at a desired rate on each weapon state (sniper rifle will shoot 50% faster in this example). For more information about weapon kinds are there, visit [BIS_fnc_itemType](BIS_fnc_itemType "BIS fnc itemType").

Retrieved from "<https://community.bistudio.com/wiki?title=setWeaponReloadingTime&oldid=364086>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")