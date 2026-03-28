From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Forces a unit to fire the given weapon.

    ⓘ

    Just like with [forceWeaponFire](forceWeaponFire "forceWeaponFire") it is possible to pass remote unit as argument, but this could be unreliable. Considering this command might need to be used in combination with [selectWeapon](selectWeapon "selectWeapon"), which takes only [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") arguments, it would make sense to execute the fire command where the unit is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") as well.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   unit fire muzzle

Parameters:
:   unit: [Object](Object "Object") - unit that is supposed to fire
:   muzzle: [String](String "String") - name of the muzzle to be fired

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   unit fire [muzzle, mode, magazine]

Parameters:
:   unit: [Object](Object "Object")
:   muzzle: [String](String "String")
:   mode: [String](String "String")
:   magazine: [String](String "String") - (Optional)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier fire "M16";

Example 2:
:   _soldier fire "SmokeShellMuzzle";

Example 3:
:   _soldier fire ["SmokeShellMuzzle", "SmokeShellMuzzle", "SmokeShellRed"];

Example 4:
:   <player> <playActionNow> "PutDown";
    <player> <selectWeapon> "DemoChargeMuzzle";
    <player> fire ["DemoChargeMuzzle", "DemoChargeMuzzle", "DemoCharge_Remote_Mag"];
    <player> <setWeaponReloadingTime> [<player>, "DemoChargeMuzzle", 0];

### Additional Information

See also:
:   [BIS_fnc_fire](BIS_fnc_fire "BIS fnc fire") [doFire](doFire "doFire") [commandFire](commandFire "commandFire") [canFire](canFire "canFire") [fireAtTarget](fireAtTarget "fireAtTarget") [forceWeaponFire](forceWeaponFire "forceWeaponFire") [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") [doArtilleryFire](doArtilleryFire "doArtilleryFire") [doSuppressiveFire](doSuppressiveFire "doSuppressiveFire") [isManualFire](isManualFire "isManualFire") [selectWeapon](selectWeapon "selectWeapon") [action ["UseWeapon"]](ArmA__Actions#USEWEAPON "ArmA: Actions") [Category:Weapons](offline_stub "Category:Weapons")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fire&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2006-08-17

[Str](offline_stub "User:Str")
:   Sometimes AI won't shoot when you use this command. It can be fixed by placing [selectWeapon](selectWeapon "selectWeapon") command before it.

:   Posted on 2007-02-02

[Ceeeb](offline_stub "User:Ceeeb")
:   In **OFP v1.96**, when a [man](Operation_Flashpoint__CfgVehicles#Man_Class_Vehicles "Operation Flashpoint: CfgVehicles") class unit is given this command, he will aim up in the air before firing his weapon. This makes it rather useless if you want to make him shoot a target. It does work with vehicles, when the vehicle is first given a [doWatch](doWatch "doWatch") or [doTarget](doTarget "doTarget") command.

:   Posted on 2007-01-20

[Bdfy](offline_stub "User:Bdfy")
:   In **ArmA v1.02**, this command is not working with weapons in the secondary turrets (like "DSHKM" in T-72)

:   Posted on 2008-01-15

[Kronzky](offline_stub "User:Kronzky")
:   To place a satchel (pipebomb) the syntax is:  
    **OFP**: unitname Fire ["put", "pipebomb"]  
    **ArmA**: unitname Fire ["pipebombmuzzle", "pipebombmuzzle", "pipebomb"];  
    *The triggering is done via a "[TOUCHOFF](Armed_Assault__Actions_List#TOUCHOFF "Armed Assault: Actions List")" action.*

:   Posted on 2010-03-18

[Mr.g-c](offline_stub "User:Mr.g-c (page does not exist)")
:   In Arma 2, AI will automatically shoot straight up. Command seems to be broken.

:   Posted on 2010-11-24

[Mikhail](offline_stub "User:Mikhail (page does not exist)")
:   Command is broken - confirmed. Use action ["USEWEAPON"](ArmA__Actions#USEWEAPON "ArmA: Actions") instead.
    Place a game logic in the editor. Name it **MyGameLogic**.
    Use this code to make **unit1** fire his primaryweapon:

    MyGameLogic <action> ["useWeapon", <primaryWeapon> unit1, unit1, 0];

:   Posted on 2011-02-25

[.kju](offline_stub "User:.kju")
:   Command works just fine in A2/OA. Make sure to execute it on **local** AI.

:   Posted on 2012-04-06

[Max Power](offline_stub "User:Max Power")
:   If it did work at one time, it does no longer. The AI (or player) is forced to look upwards or reacts to a massive recoil force before getting his shot off.

:   Posted on 2013-02-16

[hcpookie](offline_stub "User:Hcpookie")
:   Command did not work with Arma 2:ACR v1.62. Use [fireAtTarget](fireAtTarget "fireAtTarget") instead.
:   Posted on 2014-06-04 - 21:14 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   In Arma 3 in order for AI to place Claymore, for example, it is necessary to execute 3 statements - an animation, weapon select and the actual fire command. Animation is most likely for forcing unit to leave rest state, weapon select and fire kinda both go together anyway:

    _unit <playActionNow> "PutDown";
    _unit <selectWeapon> "DirectionalMineRemoteMuzzle";
    _unit fire [
    "DirectionalMineRemoteMuzzle",
    "DirectionalMineRemoteMuzzle",
    "ClaymoreDirectionalMine_Remote_Mag"
    ];

:   Posted on 2017-11-25

[Steve](offline_stub "User:SteveStevenson (page does not exist)")
:   In Arma 3, as of version 1.76, examples 2 and 3 in the section above for smoke grenades are no longer working.
    As a workaround (throwing green smoke grenades for example), you can use:

    [_soldier, "SmokeShellGreenMuzzle"] <call> <BIS_fnc_fire>;

Retrieved from "<https://community.bistudio.com/wiki?title=fire&oldid=369149>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")