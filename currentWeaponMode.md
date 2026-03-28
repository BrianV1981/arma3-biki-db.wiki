From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns current weapon mode of unit's weapon.

    ⚠

    This command will return 0 [Number](Number "Number") if given object is a vehicle instead of a person.  
    You can alternatively use

    _muzzle [=](a___b) <weaponState> <player> <select> 2;

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   currentWeaponMode gunner

Parameters:
:   gunner: [Object](Object "Object")

Return Value:
:   [String](String "String") - current mode's classname

### Examples

Example 1:
:   _weaponMode [=](a___b) currentWeaponMode <player>;

Example 2:
:   _weaponMode [=](a___b) currentWeaponMode <gunner> <vehicle> <player>;

### Additional Information

See also:
:   [SWITCHWEAPON](ArmA__Actions#SWITCHWEAPON "ArmA: Actions") [currentWeapon](currentWeapon "currentWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=currentWeaponMode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-09-27 - 18:20 (UTC)

[Pierre MGI](offline_stub "User:Pierre MGI")
:   - Be careful using this in script. This function returns these strings but also:  
    - 0 if unit is in a vehicle (pax),  
    - absolutely nothing if AH-99 helo driver or all weapons removed,  
    - "truckhorn2" if Hunter driver...  
    Absolutely nothing means: if you use a hint to display the returned value, you obtain absolutely no text,no black box, no error! Hint isn't displayed and there is no error in rpt file with compile preprocessFileLineNumbers.
    On the other hand, returned value 0 when unit is pax of a vehicle, could lead to a variable error type if your script is waiting for a string.

[Sarogahtyp](offline_stub "User:Sarogahtyp") - [c](offline_stub "Special:Contributions/Sarogahtyp")
:   Posted on Jul 04, 2022 - 12:48 (UTC)
:   To set the firemode of the current weapon of a player, simply use the workaround described by [Killzone_Kid](offline_stub "User:Killzone Kid") in the first note of the [forceWeaponFire](forceWeaponFire "forceWeaponFire") wiki entry:

    _weapon [=](a___b) <currentWeapon> <player>;
    _ammo [=](a___b) <player> <ammo> _weapon;
    <player> <setAmmo> [_weapon, 0];
    <player> <forceWeaponFire> [_weapon, "FullAuto"];
    <player> <setAmmo> [_weapon, _ammo];

Retrieved from "<https://community.bistudio.com/wiki?title=currentWeaponMode&oldid=369197>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")