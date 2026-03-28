From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

Hover & click on the images for description

### Description

Description:
:   Returns all vehicle's magazines and their ammo count (also works on supply boxes). When applied to a unit (soldier), the command behaves differently and will omit magazines already loaded into unit's weapons. Use [magazinesAmmoFull](magazinesAmmoFull "magazinesAmmoFull") to return all magazines.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   magazinesAmmo vehicle

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle or container. When transport is supplied, the command returns vehicle's magazines not the cargo. When container is supplied, the command behaves identically to [magazinesAmmoCargo](magazinesAmmoCargo "magazinesAmmoCargo")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format:

    * [String](String "String"): magazine class name
    * [Number](Number "Number"): magazine ammo count

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Alternative Syntax

Syntax:
:   magazinesAmmo [vehicle, includeEmpty]

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle.
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include empty magazines

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format:

    * [String](String "String"): magazine class name
    * [Number](Number "Number"): magazine ammo count

### Examples

Example 1:
:   _magazinesAmmo [=](a___b) magazinesAmmo <player>;
    /*
    [
    ["30Rnd_65x39_caseless_mag",30],
    ["30Rnd_65x39_caseless_mag",30],
    ["16Rnd_9x21_Mag",16],
    ["SmokeShellGreen",1],
    ["Chemlight_green",1],
    ["HandGrenade",1]
    ]
    */

Example 2:
:   _magazinesAmmo [=](a___b) magazinesAmmo Mi_48;
    /*
    [
    ["250Rnd_30mm_APDS_shells",250],
    ["250Rnd_30mm_HE_shells",250],
    ["8Rnd_LG_scalpel",8],
    ["38Rnd_80mm_rockets",38]
    ]
    */

### Additional Information

See also:
:   [magazinesAmmoFull](magazinesAmmoFull "magazinesAmmoFull") [magazinesAmmoCargo](magazinesAmmoCargo "magazinesAmmoCargo") [magazinesDetail](magazinesDetail "magazinesDetail") [magazines](magazines "magazines") [magazinesTurret](magazinesTurret "magazinesTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=magazinesAmmo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-12-20 - 14:41 (UTC)

[Actium](offline_stub "User:Actium")
:   When used on vehicles this will only return all magazines associated with a single turretPath (which one depends on the actual armament of the vehicle, usually the first armed turretPath or alternatively turretPath [-1]).   
    If you want to get all turrets' magazines, use [allTurrets](allTurrets "allTurrets") and [magazinesTurret](magazinesTurret "magazinesTurret").
    --[Actium](offline_stub "User:Actium") ([talk](offline_stub "User talk:Actium (page does not exist)")) 15:41, 20 December 2014 (CET)

Retrieved from "<https://community.bistudio.com/wiki?title=magazinesAmmo&oldid=369329>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")