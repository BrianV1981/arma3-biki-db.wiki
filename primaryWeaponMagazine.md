From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.70") [0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")

Hover & click on the images for description

### Description

Description:
:   Collects all loaded [magazines](magazines "magazines") from all [primaryWeapon](primaryWeapon "primaryWeapon") muzzles and returns them in [Array](Array "Array"), otherwise it returns []. This command is used for infantry weapons only.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   primaryWeaponMagazine unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   <hint> <str> primaryWeaponMagazine <player>; //["30Rnd_65x39_caseless_mag"]

Example 2:
:   _array [=](a___b) primaryWeaponMagazine <player>;
    <if> (<count> _array [>](a_greater_b) 0) <then> {
    <hint> ("Primary weapon is loaded with " [+](_) (_array <select> 0) [+](_) "!");
    } <else> {
    <if> (<primaryWeapon> <player> [!=](a____b) "") <then> {
    <hint> "Primary weapon is not loaded!";
    } <else> {
    <hint> "Player doesn't have a primary weapon!";
    };
    };

### Additional Information

See also:
:   [primaryWeapon](primaryWeapon "primaryWeapon") [primaryWeaponItems](primaryWeaponItems "primaryWeaponItems") [addPrimaryWeaponItem](addPrimaryWeaponItem "addPrimaryWeaponItem") [removePrimaryWeaponItem](removePrimaryWeaponItem "removePrimaryWeaponItem") [removeAllPrimaryWeaponItems](removeAllPrimaryWeaponItems "removeAllPrimaryWeaponItems") [handgunMagazine](handgunMagazine "handgunMagazine") [secondaryWeaponMagazine](secondaryWeaponMagazine "secondaryWeaponMagazine") [binocularMagazine](binocularMagazine "binocularMagazine")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=primaryWeaponMagazine&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Jun 08, 2014 - 21:52 (UTC)
:   This function returns an array like ["type of magazine loaded in primary weapon", "type of grenade loaded in launcher if exist"]   
    For example ["30Rnd_556x45_Stanag", "1Rnd_HE_Grenade_shell"], with no consideration about amount of these ammo.  
    However, be careful if you intend to use it in expression like : (magazines _unit) - (primaryWeaponMagazine _unit), i.e. magazines "minus" this array,  
    The result will inventory all magazines (with grenades, chemlights...) except ALL magazines (and grenades eventually) belonging to the TYPE of the loaded one! i.e. you suppress ALL "30Rnd_556x45_Stanag" but the "30Rnd_556x45_Stanag_Tracer_Green" are still remaining.  
    If you kill the unit, the same expression will return a consistent inventory as primary weapon "disappears" and primaryWeaponMagazine is empty. "30Rnd_556x45_Stanag" are back!

Retrieved from "<https://community.bistudio.com/wiki?title=primaryWeaponMagazine&oldid=377142>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")