From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Add a weapon to a unit. Infantry units can only carry weapons in their respective slots (primary, secondary and handgun),
    the addWeaponGlobal command will replace the weapon currently in a slot with the added weapon if it shares the same slot.
    This command can link items to respective slots as well, in which case the functionality is identical to [linkItem](linkItem "linkItem").
    To make sure the added weapon is loaded and ready, add the magazine first.

    ⓘ

    This command was broken when used on dedicated server and fixed on [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00").

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")[Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   object addWeaponGlobal weapon

Parameters:
:   object : [Object](Object "Object") - unit or vehicle to add the weapon to
:   weapon: [String](String "String") - weapon class name

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Alternative Syntax

Syntax:
:   object addWeaponGlobal [weapon, autoselect]

Parameters:
:   object: [Object](Object "Object") - unit or vehicle to add the weapon to
:   weapon: [String](String "String") - weapon class name. See the topic [Category:Weapons](offline_stub "Category:Weapons") for reference about possible values.
:   autoselect: [String](String "String") - (Optional, default [true](true "true")) [false](false "false") to abort weapon autoselection if no weapon was selected.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   {
    [_x](Magic_Variables#x) <addMagazineGlobal> "Laserbatteries";
    [_x](Magic_Variables#x) addWeaponGlobal "Laserdesignator";
    } <forEach> <allUnits>;

Example 2:
:   {
    <if> (<typeOf> [_x](Magic_Variables#x) [==](a____b) "O_Heli_Attack_02_black_F") <then>
    {
    [_x](Magic_Variables#x) <addMagazineGlobal> "38Rnd_80mm_rockets";
    [_x](Magic_Variables#x) addWeaponGlobal "rockets_Skyfire";
    };
    } <forEach> <vehicles>;

### Additional Information

See also:
:   [removeWeaponGlobal](removeWeaponGlobal "removeWeaponGlobal") [addWeapon](addWeapon "addWeapon") [addMagazine](addMagazine "addMagazine") [addMagazineGlobal](addMagazineGlobal "addMagazineGlobal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addWeaponGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jul 07, 2015 - 18:42 (UTC)
:   If you do not remove weapon first, using this command from dedicated server will duplicate weapon.

Retrieved from "<https://community.bistudio.com/wiki?title=addWeaponGlobal&oldid=373148>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")