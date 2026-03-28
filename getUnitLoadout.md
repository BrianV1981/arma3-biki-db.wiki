From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Returns a **[Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")** with all assigned items, weapons, containers and their stored items.

    ⓘ

    The config should contain the following standard entries: Show text

    ```
    class MyLoadout
    {
    	uniformClass = "U_B_CombatUniform_mcam";
    	backpack = "B_AssaultPack_mcamo";
    	linkedItems[] = { "V_PlateCarrier1_rgr", "H_HelmetB", "ItemCompass", "ItemWatch", "ItemRadio", "NVGoggles" };
    	weapons[] = { "arifle_MX_ACO_pointer_F", "hgun_P07_F" };
    	items[] = { "FirstAidKit", "FirstAidKit", "FirstAidKit" };
    	magazines[] = {
    		"30Rnd_65x39_caseless_mag", "16Rnd_9x21_Mag",
    		"SmokeShell",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade",
    		"HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade", "HandGrenade"
    	};
    };
    ```

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax 1

Syntax:
:   getUnitLoadout unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")

### Syntax 2

Syntax:
:   getUnitLoadout [unit, fullMagazines]

Parameters:
:   unit: [Object](Object "Object")
:   fullMagazines: [Boolean](Boolean "Boolean") - [true](true "true") to top up used magazines

Return Value:
:   [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")

### Syntax 3

Syntax:
:   getUnitLoadout name

Parameters:
:   name: [String](String "String") - CfgVehicles classname from which to extract the loadout

Return Value:
:   [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")

### Syntax 4

Syntax:
:   getUnitLoadout config

Parameters:
:   config: [Config](Config "Config") - loadout config class

Return Value:
:   [Unit Loadout Array](Unit_Loadout_Array "Unit Loadout Array")

### Examples

Example 1:
:   getUnitLoadout <player>;

Example 2:
:   getUnitLoadout [<player>, <true>];

Example 3:
:   getUnitLoadout "B_Soldier_F";

Example 4:
:   getUnitLoadout (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "B_Soldier_F");

Example 5:
:   getUnitLoadout (<missionConfigFile> [>>](config_greater_greater_name) "MyLoadout");

### Additional Information

See also:
:   [setUnitLoadout](setUnitLoadout "setUnitLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getUnitLoadout&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getUnitLoadout&oldid=377568>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")