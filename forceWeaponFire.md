From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   The unit will be forced to fire weapon from the given muzzle. The weapon will not fire if firemode passed as parameter is not supported by the given muzzle. The muzzle could belong to a vehicle weapon and unit in this case will be the unit operating this weapon. Doesnt't seem to work for units in FFV positions. Works on [player](player "player"). See also: [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire")

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   unit forceWeaponFire [muzzle, firemode]

Parameters:
:   unit: [Object](Object "Object") - unit alone or in vehicle
:   muzzle: [String](String "String")
:   firemode: [String](String "String") - common options are "Single", "Burst", "FullAuto". For the full list of a weapon firemodes:

    <hint> <str> (<getArray> (<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) <currentWeapon> <player> [>>](config_greater_greater_name) "modes"));

    If *modes[]* param in config for the weapon says *{"this"}*, then the same classname as for the weapon param ([currentWeapon](currentWeapon "currentWeapon") [player](player "player")) should be used as firemode param.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _unit forceWeaponFire ["arifle_MX_F", "Single"];
    _unit forceWeaponFire ["hgun_ACPC2_F", "hgun_ACPC2_F"];
    _unit forceWeaponFire ["HandGrenadeMuzzle","HandGrenadeMuzzle"];
    _unit forceWeaponFire ["MiniGrenadeMuzzle","MiniGrenadeMuzzle"];
    _unit forceWeaponFire ["HandGrenade_Stone","HandGrenade_Stone"];
    _unit forceWeaponFire ["SmokeShellMuzzle","SmokeShellMuzzle"];
    _unit forceWeaponFire ["ChemlightGreenMuzzle","ChemlightGreenMuzzle"];
    _unit forceWeaponFire ["IRGrenade","IRGrenade"];
    _unit forceWeaponFire ["Laserdesignator","Laserdesignator"];

Example 2:
:   <gunner> blackfoot forceWeaponFire ["gatling_20mm", "close"];

### Additional Information

See also:
:   [currentWeapon](currentWeapon "currentWeapon") [currentWeaponMode](currentWeaponMode "currentWeaponMode") [setWeaponReloadingTime](setWeaponReloadingTime "setWeaponReloadingTime") [selectWeapon](selectWeapon "selectWeapon") [fire](fire "fire") [doFire](doFire "doFire") [commandFire](commandFire "commandFire") [canFire](canFire "canFire") [fireAtTarget](fireAtTarget "fireAtTarget") [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") [doArtilleryFire](doArtilleryFire "doArtilleryFire") [doSuppressiveFire](doSuppressiveFire "doSuppressiveFire") [isManualFire](isManualFire "isManualFire") [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forceWeaponFire&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2013-08-25

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   Here is a neat workaround trick for firemode change from a script:

    _weapon [=](a___b) <currentWeapon> <player>;
    _ammo [=](a___b) <player> <ammo> _weapon;
    <player> <setAmmo> [_weapon, 0];
    <player> forceWeaponFire [_weapon, "FullAuto"];
    <player> <setAmmo> [_weapon, _ammo];
:   Posted on 2014-04-14

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5")
:   (A3 1.16) forceWeaponFire is no longer only limited to units, but can remote aircrafts weapon firing as well. Passed source unit should be the correct one who controls the weapon, if passed mode is "this", use the weapon name instead:

    _weapon [=](a___b) (<weapons> _veh) <select> 3;
    _mode [=](a___b) (<getArray> (<configFile> [>>](config_greater_greater_name) "cfgweapons" [>>](config_greater_greater_name) _weapon [>>](config_greater_greater_name) "modes")) <select> 0;
    <if> (_mode [==](a____b) "this") <then> {_mode [=](a___b) _weapon;};
    (<driver> _veh) forceWeaponFire [_weapon, _mode];
    //Force a CAS fire a rocket.

    Currently this command is not available for land vehicle remote fire.

:   Posted on 2014-09-02

[Benargee](offline_stub "User:Benargee")
:   Similar to Killzone_Kid's note, This fires the units current weapon in its current firemode.

    _unit forceWeaponFire [<weaponState> _unit <select> 1, <weaponState> _unit <select> 2];

:   Posted on 2015-01-03 - 14:55 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   fireAtTarget command can be used to force fire gunner weapon in vehicles. A gunner must be present.

    _veh <fireAtTarget> [<objNull>];

    Will fire one shot even if player is gunner.
    [fire](fire "fire") command can also be used to fire vehicle weapon, like smoke launcher for example:

    <vehicle> <player> <fire> "SmokeLauncher";

    And if this doesn't work, it is possible to force fire via action

    tank <action> ["UseWeapon", tank, <commander> tank, 0];

Retrieved from "<https://community.bistudio.com/wiki?title=forceWeaponFire&oldid=369347>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")