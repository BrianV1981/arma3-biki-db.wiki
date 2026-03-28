From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns DLC information about given object or model.

Groups:
:   [DLC](offline_stub "Category:Command Group: DLC")

### Syntax

Syntax:
:   getAssetDLCInfo asset

Parameters:
:   asset: [Object](Object "Object") or [String](String "String") - object reference or path to the model

Return Value:
:   [Array](Array "Array") with [isDlc, isOwned, isInstalled, isAvailable, appID, DLCName]

    * isDlc: [Boolean](Boolean "Boolean") - the asset belongs to a DLC
    * isOwned: [Boolean](Boolean "Boolean")
    * isInstalled: [Boolean](Boolean "Boolean")
    * isAvailable: [Boolean](Boolean "Boolean")
    * appID: [String](String "String") - actual steam item ID or "0" for none or "-1" for unknown
    * DLCName: [String](String "String") - actual DLC name or ""

### Alternative Syntax

Syntax:
:   getAssetDLCInfo [class, config]

Parameters:
:   class: [String](String "String") - class name of the asset
:   config: [Config](Config "Config") - (Optional, default <configFile> [>>](config_greater_greater_name) "CfgVehicles") config in which to search

Return Value:
:   [Array](Array "Array") with [isDlc, isOwned, isInstalled, isAvailable, appID, DLCName]

    * isDlc: [Boolean](Boolean "Boolean") - the asset belongs to a DLC
    * isOwned: [Boolean](Boolean "Boolean")
    * isInstalled: [Boolean](Boolean "Boolean")
    * isAvailable: [Boolean](Boolean "Boolean")
    * appID: [String](String "String") - actual steam item ID or "0" for none or "-1" for unknown
    * DLCName: [String](String "String") - actual DLC name or ""

### Examples

Example 1:
:   getAssetDLCInfo <player>;

Example 2:
:   getAssetDLCInfo "a3\Weapons_F_Enoch\Rifles\MSBS\MSBS65_F";

Example 3:
:   getAssetDLCInfo ["C_Van_01_transport_F"];

Example 4:
:   getAssetDLCInfo ["arifle_AK12_F", <configFile> [>>](config_greater_greater_name) "CfgWeapons"];

### Additional Information

See also:
:   [getDLCs](getDLCs "getDLCs") [getObjectDLC](getObjectDLC "getObjectDLC") [getPersonUsedDLCs](getPersonUsedDLCs "getPersonUsedDLCs") [getMissionDLCs](getMissionDLCs "getMissionDLCs") [getDLCAssetsUsageByName](getDLCAssetsUsageByName "getDLCAssetsUsageByName") [getDLCAssetsUsage](getDLCAssetsUsage "getDLCAssetsUsage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAssetDLCInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getAssetDLCInfo&oldid=377656>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: DLC](offline_stub "Category:Command Group: DLC")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")