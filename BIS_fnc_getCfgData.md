From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Smart-return number, text or array value from config.

    * Default syntax works for any config.
    * Alternative syntax is for working comfortably with [Description.ext](Description.ext "Description.ext").

Execution:
:   [call](call "call")

Groups:
:   [Configs](offline_stub "Category:Function Group: Configs")

### Syntax

Syntax:
:   config call BIS_fnc_getCfgData

Parameters:
:   config: [Config](Config "Config") - [Config](Config "Config") path

Return Value:
:   [Array](Array "Array"), [String](String "String"), [Number](Number "Number") or [nil](nil "nil")

### Alternative Syntax

Syntax:
:   array call BIS_fnc_getCfgData

Parameters:
:   [Array](Array "Array") of [Strings](String "String") - [missionConfigFile](missionConfigFile "missionConfigFile") classes and an attribute

Return Value:
:   [Array](Array "Array"), [String](String "String"), [Number](Number "Number") or [nil](nil "nil")

### Examples

Example 1:
:   <private> _value [=](a___b) (<configFile> [>>](config_greater_greater_name) "BulletBubbles" [>>](config_greater_greater_name) "BulletBubbles1" [>>](config_greater_greater_name) "type") <call> BIS_fnc_getCfgData;

Example 2:
:   <private> _value [=](a___b) (<missionConfigFile> [>>](config_greater_greater_name) "Hubs" [>>](config_greater_greater_name) "A1" [>>](config_greater_greater_name) "QuickStart" [>>](config_greater_greater_name) "trigger") <call> BIS_fnc_getCfgData;

### Additional Information

See also:
:   [BIS_fnc_getCfgDataArray](BIS_fnc_getCfgDataArray "BIS fnc getCfgDataArray") [BIS_fnc_getCfgDataObject](BIS_fnc_getCfgDataObject "BIS fnc getCfgDataObject") [BIS_fnc_getCfgDataPool](BIS_fnc_getCfgDataPool "BIS fnc getCfgDataPool") [BIS_fnc_getCfgDataBool](BIS_fnc_getCfgDataBool "BIS fnc getCfgDataBool")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_getCfgData&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_getCfgData&oldid=363873>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Configs](offline_stub "Category:Function Group: Configs")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")