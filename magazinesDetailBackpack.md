From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")

Hover & click on the images for description

### Description

Description:
:   Returns an array with the type names of all the unit's backpack magazines.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   magazinesDetailBackpack unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Alternative Syntax

Syntax:
:   magazinesDetailBackpack [unit, includeEmpty, includeLoaded]

Parameters:
:   unit: [Object](Object "Object") - unit
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include empty magazines
:   includeLoaded: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include magazines loaded in weapons (Since Arma 3 v2.07.148195)

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   magazinesDetailBackpack <player>;
    /*
    [
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000011/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000012/2]",
    "Chemlight (Green)(1/1)[id/cr:10000027/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000013/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000014/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000015/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000016/2]",
    "6.5 mm 30Rnd Sand Mag(30/30)[id/cr:10000017/2]",
    "9 mm 16Rnd Mag(16/16)[id/cr:10000019/2]",
    "9 mm 16Rnd Mag(16/16)[id/cr:10000020/2]",
    "RGO Grenade(1/1)[id/cr:10000021/2]",
    "RGO Grenade(1/1)[id/cr:10000022/2]",
    "IR Grenade [NATO](1/1)[id/cr:10000023/2]",
    "IR Grenade [NATO](1/1)[id/cr:10000024/2]",
    "Smoke Grenade (White)(1/1)[id/cr:10000025/2]",
    "Smoke Grenade (Green)(1/1)[id/cr:10000026/2]",
    "Chemlight (Green)(1/1)[id/cr:10000028/2]"
    ]
    */

### Additional Information

See also:
:   [magazinesDetail](magazinesDetail "magazinesDetail") [magazinesDetailUniform](magazinesDetailUniform "magazinesDetailUniform") [magazinesDetailVest](magazinesDetailVest "magazinesDetailVest") [currentMagazineDetail](currentMagazineDetail "currentMagazineDetail")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=magazinesDetailBackpack&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Sep 12, 2021 - 22:07 (UTC)
:   To return the ammo count in each magazine, you can use this code:

    magazinesDetailBackpack <player> <apply> {
    <private> _reverse [=](a___b) <reverse> [_x](Magic_Variables#x);
    private_i1 [=](a___b) (_reverse <find> "[)") [+](_) 1;
    private_i2 [=](a___b) (_reverse <find> ["/", _id1]) [+](_) 1;
    private_i3 [=](a___b) _reverse <find> ["(", _id2];
    <parseNumber> <reverse> (_reverse <select> [_i2, _i3 <-> _i2]); // return cnt
    };

Retrieved from "<https://community.bistudio.com/wiki?title=magazinesDetailBackpack&oldid=377201>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.04](offline_stub "Category:Introduced with Arma 3 version 1.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")