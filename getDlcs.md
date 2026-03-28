From Bohemia Interactive Community

(Redirected from [getDlcs](index "getDlcs"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Returns array of app IDs of DLCs.

Groups:
:   [DLC](offline_stub "Category:Command Group: DLC")

### Syntax

Syntax:
:   getDLCs filter

Parameters:
:   filter: [Number](Number "Number") one of:

    * 0 - all
    * 1 - owned
    * 2 - not owned

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - App IDs

### Examples

Example 1:
:   _ownedDLCs [=](a___b) getDLCs 1;

Example 2:
:   _hasKarts [=](a___b) (288520 <in> (getDLCs 1));

### Additional Information

See also:
:   [getObjectDLC](getObjectDLC "getObjectDLC") [getPersonUsedDLCs](getPersonUsedDLCs "getPersonUsedDLCs") [getMissionDLCs](getMissionDLCs "getMissionDLCs") [getDLCAssetsUsageByName](getDLCAssetsUsageByName "getDLCAssetsUsageByName") [getDLCAssetsUsage](getDLCAssetsUsage "getDLCAssetsUsage") [getAssetDLCInfo](getAssetDLCInfo "getAssetDLCInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getDLCs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Apr 07, 2015 - 20:27 (UTC)
:   App ID can be found in CfgMods. Here is an example path from zeus using the Splendid Config Viewer:

    <configFile> [>>](config_greater_greater_name) "CfgMods" [>>](config_greater_greater_name) "Curator" [>>](config_greater_greater_name) "appId"

    This method can be used to find app IDs without having to find a list like the one above.  
    I am also pretty sure you are able to define your own app ID for your own mods using this method.

Retrieved from "<https://community.bistudio.com/wiki?title=getDLCs&oldid=377087>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: DLC](offline_stub "Category:Command Group: DLC")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")