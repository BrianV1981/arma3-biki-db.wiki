From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns entity's weapons information including weapon index and firemode.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   unit weaponsInfo [weaponOrMuzzle, onlyLoaded]

Parameters:
:   unit: [Object](Object "Object") - person
:   weaponOrMuzzle: [String](String "String") - name of the weapon or muzzle (returns whichever matches first) or "" to return all weapons
:   onlyLoaded: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to return loaded weapons only

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [weaponIndex, isSelected, weaponName, muzzleName, firemode, magazineName, ammoCount, isPrimary] (or an empty []):

    * weaponIndex: [Number](Number "Number") - internal weapon index (changes frequently) used with "SwitchWeapon" and "UseWeapon" [actions](action "action")
    * isSelected: [Boolean](Boolean "Boolean") - [true](true "true") if this weapon is currently selected
    * weaponName: [String](String "String") - weapon name
    * muzzleName: [String](String "String") - muzzle name
    * firemode: [String](String "String") - firemode that is set for this 'weaponIndex'
    * magazineName: [String](String "String") - name of the loaded magazine or ""
    * ammoCount: [Number](Number "Number") - magazine ammo count or -1
    * isPrimary: [Boolean](Boolean "Boolean") - [true](true "true") if this muzzle is considered primary by the engine (Since Arma 3 2.14)

### Examples

Example 1:
:   Find weapon with FullAuto firemode and switch to it:

    <private> _weapons [=](a___b) <player> weaponsInfo [<currentMuzzle> <player>, <true>];
    <private> _found [=](a___b) _weapons <findIf> { [_x](Magic_Variables#x) <select> 4 [==](a____b) "FullAuto" };
    <if> (_found [>](a_greater_b) -1) <then> { <action> ["SwitchWeapon", <player>, <player>, _weapons <select> _found <select> 0] };

### Additional Information

See also:
:   [weaponState](weaponState "weaponState") [weaponReloadingTime](weaponReloadingTime "weaponReloadingTime") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=weaponsInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=weaponsInfo&oldid=377065>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")