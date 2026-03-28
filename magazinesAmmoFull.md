From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

Hover & click on the images for description

### Description

Description:
:   Returns array of arrays of all unit's or vehicle's magazines with extended information about them.
    The magazines returned are for primary gunner. If you need magazines for all turrets, see [magazinesAllTurrets](magazinesAllTurrets "magazinesAllTurrets").

    ⚠

    This command does not return empty magazines from containers, only from the weapon. Use [magazinesAmmoCargo](magazinesAmmoCargo "magazinesAmmoCargo") instead.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   magazinesAmmoFull entity

Parameters:
:   entity: [Object](Object "Object") - unit or vehicle

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format:

    * [String](String "String"): magazine class name
    * [Number](Number "Number"): magazine ammo count
    * [Boolean](Boolean "Boolean"): is magazine loaded
    * [Number](Number "Number"): magazine type:
      + -1 = n/a (default if magazine is not loaded)
      + 0 - grenade
      + 1 - primary weapon mag
      + 2 - handgun mag
      + 4 - secondary weapon mag
      + 4096 - binocular weapon mag
      + 65536 - vehicle mag
    * [String](String "String"): magazine location: "Vest", "Uniform", "Backpack", "" or [currentMuzzle](currentMuzzle "currentMuzzle") if the magazine is loaded
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") [Number](Number "Number"): magazine id, starts with 10000000; use <toFixed> 0; to see this number in a human readable format
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") [Number](Number "Number"): magazine creator

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

### Alternative Syntax

Syntax:
:   magazinesAmmoFull [vehicle, includeEmpty]

Parameters:
:   vehicle: [Object](Object "Object") - unit or vehicle
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include empty magazines

Return Value:
:   same as [Primary Syntax](#Syntax)

### Examples

Example 1:
:   <toFixed> 0;
    magazinesAmmoFull <player>;
    /*
    [
    ["30Rnd_65x39_caseless_mag",30,false,-1,"Uniform",10000003,0],
    ["Chemlight_green",1,true,0,"ChemlightGreenMuzzle",10000016,0],
    ["30Rnd_65x39_caseless_mag",30,false,-1,"Vest",10000008,0],
    ["30Rnd_65x39_caseless_mag",30,false,-1,"Vest",10000009,0],
    ["30Rnd_65x39_caseless_mag",30,false,-1,"Vest",10000010,0],
    ["HandGrenade",1,true,0,"HandGrenadeMuzzle",10000018,0],
    ["HandGrenade",1,false,-1,"Vest",10000019,0],
    ["30Rnd_65x39_caseless_mag",30,true,1,"arifle_MX_ACO_pointer_F",10000001,0],
    ["16Rnd_9x21_Mag",16,true,2,"hgun_P07_F",10000011,0]
    ]
    */

Example 2:
:   <toFixed> 0;
    magazinesAmmoFull Mi_48;
    /*
    [
    ["250Rnd_30mm_HE_shells_Tracer_Green",250,true,65536,"HE",10000043,0],
    ["250Rnd_30mm_APDS_shells_Tracer_Green",250,true,65536,"AP",10000044,0],
    ["Laserbatteries",1,true,65536,"Laserdesignator_mounted",10000045,0],
    ["PylonRack_4Rnd_LG_scalpel",4,false,-1,"",10000049,0],
    ["PylonRack_19Rnd_Rocket_Skyfire",19,false,-1,"",10000051,0],
    ["PylonRack_19Rnd_Rocket_Skyfire",19,false,-1,"",10000052,0],
    ["PylonRack_4Rnd_LG_scalpel",4,false,-1,"",10000053,0]
    ]
    */

### Additional Information

See also:
:   [magazinesAmmo](magazinesAmmo "magazinesAmmo") [magazinesAmmoCargo](magazinesAmmoCargo "magazinesAmmoCargo") [magazinesDetail](magazinesDetail "magazinesDetail") [magazines](magazines "magazines") [magazinesTurret](magazinesTurret "magazinesTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=magazinesAmmoFull&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Actium](offline_stub "User:Actium") - [c](offline_stub "Special:Contributions/Actium")
:   Posted on Dec 20, 2014 - 14:40 (UTC)
:   When used on vehicles this will only return all magazines associated with a single turretPath (which one depends on the actual armament of the vehicle, usually the first armed turretPath or alternatively turretPath [-1]).  
    If you want to get all turrets' magazines, use [allTurrets](allTurrets "allTurrets") and [magazinesTurret](magazinesTurret "magazinesTurret").

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Feb 10, 2015 - 04:40 (UTC)
:   As Actium said, this function seems to extract data from:

    <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _the_vehicle_you_want [>>](config_greater_greater_name) "Turrets" [>>](config_greater_greater_name) "MainTurret"[>>](config_greater_greater_name) "magazines"

    Some vehicles return an empty field {} because magazines are in straight in:

    <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _the_vehicle_you_want [>>](config_greater_greater_name) "magazines" // often dedicated to flares only

    This is the case of WY-55 Hellcat. This function returns an empty array.

Retrieved from "<https://community.bistudio.com/wiki?title=magazinesAmmoFull&oldid=343867>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")