From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.27") [1.27](offline_stub "Category:Introduced with Operation Flashpoint version 1.27")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Selects the given weapon.

    ⓘ

    Passing empty string will not deselect current weapon. Use 'SwitchWeapon' [action](action "action") instead:

    <player> <action> ["SwitchWeapon", <player>, <player>, -1]

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   unitName selectWeapon muzzleName

Parameters:
:   unitName: [Object](Object "Object")
:   muzzleName: [String](String "String") - name of the weapon or muzzle

    ⚠

    For weapons that have **more than one muzzle**, you have to input the **muzzleName** and not the **weaponName**.

    * In Operation Flashpoint, in most cases, both names are the same. But check.
    * In Armed Assault the weaponNames and muzzleNames are different.
    * For muzzle names see [CfgWeapons](offline_stub "Category:Weapons").

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Alternative Syntax

Syntax:
:   unit selectWeapon [weapon, muzzle, firemode]

Parameters:
:   unit: [Object](Object "Object") - person. This argument has to be [local](local "local"), or it can be remote when executed on the [server](isServer "isServer")
:   weapon: [String](String "String") - name of the weapon, personal or vehicle's weapon (see [weaponState](weaponState "weaponState"))
:   muzzle: [String](String "String") - name of the selected muzzle (see [weaponState](weaponState "weaponState"))
:   firemode: [String](String "String") - name of the firemode (see [weaponState](weaponState "weaponState"))

Return Value:
:   [Boolean](Boolean "Boolean") or [Nothing](Nothing "Nothing") - [true](true "true") on success, [false](false "false") on failure, [Nothing](Nothing "Nothing") when the call to the command is dispatched over network

### Examples

Example 1:
:   _soldier1 selectWeapon "LAWLauncher";

Example 2:
:   <player> selectWeapon "M203Muzzle";

Example 3:
:   <player> selectWeapon ["arifle_MX_GL_ACO_F", "arifle_MX_GL_ACO_F", "FullAuto"];

### Additional Information

See also:
:   [fire](fire "fire") [forceWeaponFire](forceWeaponFire "forceWeaponFire") [primaryWeapon](primaryWeapon "primaryWeapon") [handgunWeapon](handgunWeapon "handgunWeapon") [secondaryWeapon](secondaryWeapon "secondaryWeapon") [weapons](weapons "weapons") [action SwitchWeapon](ArmA__Actions#SWITCHWEAPON "ArmA: Actions") [action SwitchMagazine](ArmA__Actions#SWITCHMAGAZINE "ArmA: Actions") [isSwitchingWeapon](isSwitchingWeapon "isSwitchingWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectWeapon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Aug 05, 2008 - 09:49 (UTC)
:   Rather than simply using selectWeapon to select your default weapon after adding them to your player, it is recommended you use a script instead similar to the following, which caters for multiple muzzles:  
    SelectWeapon.sqf

    // Desc: select default weapon & handle multiple muzzles
    <if> (<count> <weapons> <player> [>](a_greater_b) 0) <then>
    {
    <private> ['_type', '_muzzles'];
    _type [=](a___b) ((<weapons> <player>) <select> 0);
    // check for multiple muzzles (eg: GL)
    _muzzles [=](a___b) <getArray> (<configFile> [>>](config_greater_greater_name) "cfgWeapons" [>>](config_greater_greater_name) _type [>>](config_greater_greater_name) "muzzles");
    <if> (<count> _muzzles [>](a_greater_b) 1) <then>
    {
    <player> selectWeapon (_muzzles <select> 0);
    }
    <else>
    {
    <player> selectWeapon _type;
    };
    };

[MaestrO.fr](offline_stub "User:MaestrO.fr (page does not exist)") - [c](offline_stub "Special:Contributions/MaestrO.fr")
:   Posted on Mar 22, 2010 - 15:45 (UTC)
:   Can be used with [primaryWeapon](primaryWeapon "primaryWeapon") to select the primary weapon.
    An example with muzzle care (see Dr_EyeBall note) :

    <if> ((<primaryWeapon> <player>) [!=](a____b) "") <then>
    {
    <private> ['_type', '_muzzles'];
    _type [=](a___b) <primaryWeapon> <player>;
    // check for multiple muzzles (eg: GL)
    _muzzles [=](a___b) <getArray> (<configFile> [>>](config_greater_greater_name) "cfgWeapons" [>>](config_greater_greater_name) _type [>>](config_greater_greater_name) "muzzles");
    <if> (<count> _muzzles [>](a_greater_b) 1) <then>
    {
    <player> selectWeapon (_muzzles <select> 0);
    }
    <else>
    {
    <player> selectWeapon _type;
    };
    };

Retrieved from "<https://community.bistudio.com/wiki?title=selectWeapon&oldid=373007>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.27](offline_stub "Category:Introduced with Operation Flashpoint version 1.27")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")