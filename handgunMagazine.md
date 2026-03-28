From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.70") [0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Collects all loaded [magazines](magazines "magazines") from all [handgunWeapon](handgunWeapon "handgunWeapon") muzzles and returns them in [Array](Array "Array"), otherwise it returns []. This command is used for infantry weapons only.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   handgunMagazine unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   <hint> <str> handgunMagazine <player>; // ["16Rnd_9x21_Mag"]

Example 2:
:   _array [=](a___b) handgunMagazine <player>;
    <if> (<count> _array [>](a_greater_b) 0) <then> {
    <hint> ("Handgun is loaded with " [+](_) (_array <select> 0) [+](_) "!");
    } <else> {
    <if> (<handgunWeapon> <player> [!=](a____b) "") <then> {
    <hint> "Handgun is not loaded!";
    } <else> {
    <hint> "Player doesn't have a handgun!";
    };
    };

### Additional Information

See also:
:   [handgunWeapon](handgunWeapon "handgunWeapon") [handgunItems](handgunItems "handgunItems") [addHandgunItem](addHandgunItem "addHandgunItem") [removeHandgunItem](removeHandgunItem "removeHandgunItem") [removeAllHandgunItems](removeAllHandgunItems "removeAllHandgunItems") [primaryWeaponMagazine](primaryWeaponMagazine "primaryWeaponMagazine") [secondaryWeaponMagazine](secondaryWeaponMagazine "secondaryWeaponMagazine") [binocularMagazine](binocularMagazine "binocularMagazine")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=handgunMagazine&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=handgunMagazine&oldid=377157>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.70](offline_stub "Category:Introduced with Arma 3 version 0.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")