From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns an array of strings with description of all vehicle's magazines, their ammo count (current/default) and their ids for the primary gunner.
    When applied to a unit (soldier), the command behaves differently and will omit magazines already loaded into unit's weapons. Use [currentMagazineDetail](currentMagazineDetail "currentMagazineDetail") to get this information for a currently loaded magazine.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   magazinesDetail vehicle

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Alternative Syntax

Syntax:
:   magazinesDetail [vehicle, includeEmpty, includeLoaded]

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include empty magazines
:   includeLoaded: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include magazines loaded in weapons (Since Arma 3 v2.07.148195)

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _magazinesDetail [=](a___b) magazinesDetail <player>;
    /*
    [
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000003/0]",
    "Chemlight (Green)(1/1)[id/cr:10000020/0]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000012/0]",
    "RGO Grenade(1/1)[id/cr:10000016/0]",
    "RGO Grenade(1/1)[id/cr:10000017/0]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000070/0]",
    "PCML Missile(1/1)[id/cr:10000072/0]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000001/0]",
    "9 mm 16Rnd Mag(16/16)[id/cr:10000013/0]"
    ]
    */

Example 2:
:   _magazinesDetail [=](a___b) magazinesDetail Mi_48;
    /*
    [
    "30 mm HE Tracer (Green) Shells(250/250)[id/cr:10000043/0]",
    "30 mm APDS Tracer (Green) Shells(250/250)[id/cr:10000044/0]",
    "Designator Batteries(1/1)[id/cr:10000045/0]",
    "Scalpel 4x(4/4)[id/cr:10000049/0]",
    "Skyfire 19x(19/19)[id/cr:10000051/0]",
    "Skyfire 19x(19/19)[id/cr:10000052/0]",
    "Scalpel 4x(4/4)[id/cr:10000053/0]"
    ]
    */

### Additional Information

See also:
:   [currentMagazineDetail](currentMagazineDetail "currentMagazineDetail") [magazines](magazines "magazines") [magazinesTurret](magazinesTurret "magazinesTurret") [magazinesAmmo](magazinesAmmo "magazinesAmmo") [magazinesAmmoFull](magazinesAmmoFull "magazinesAmmoFull") [magazinesDetailUniform](magazinesDetailUniform "magazinesDetailUniform") [magazinesDetailVest](magazinesDetailVest "magazinesDetailVest") [magazinesDetailBackpack](magazinesDetailBackpack "magazinesDetailBackpack")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=magazinesDetail&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Sep 12, 2021 - 22:06 (UTC)
:   To return the ammo count in each magazine, you can use this code:

    magazinesDetail <player> <apply> {
    <private> _reverse [=](a___b) <reverse> [_x](Magic_Variables#x);
    private_i1 [=](a___b) (_reverse <find> "[)") [+](_) 1;
    private_i2 [=](a___b) (_reverse <find> ["/", _id1]) [+](_) 1;
    private_i3 [=](a___b) _reverse <find> ["(", _id2];
    <parseNumber> <reverse> (_reverse <select> [_i2, _i3 <-> _i2]); // return cnt
    };

Retrieved from "<https://community.bistudio.com/wiki?title=magazinesDetail&oldid=377200>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")