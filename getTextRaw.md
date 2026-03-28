From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Returns raw text from config entry. If entry is subject to  [localization](localize "localize"), the translation key is returned. To obtain the  [localized](isLocalized "isLocalized") text, see [getText](getText "getText").

Groups:
:   [Config](offline_stub "Category:Command Group: Config")[Localization](offline_stub "Category:Command Group: Localization")

### Syntax

Syntax:
:   getTextRaw config

Parameters:
:   config: [Config](Config "Config")

Return Value:
:   [String](String "String") - raw text value

### Examples

Example 1:
:   <private> _text [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Thing" [>>](config_greater_greater_name) "displayName"); // "Get in %1 as Driver"
    <private> _rawText [=](a___b) getTextRaw (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Thing" [>>](config_greater_greater_name) "displayName"); // "$STR_ACTION_GETIN_DRIVER"
    <private> _localized [=](a___b) <localize> _text; // "Get in %1 as Driver"
    _localized [==](a____b) _text; // true

### Additional Information

See also:
:   [Stringtable.xml](Stringtable.xml "Stringtable.xml") [localize](localize "localize") [isLocalized](isLocalized "isLocalized") [diag_localized](diag_localized "diag localized") [BIS_fnc_localize](BIS_fnc_localize "BIS fnc localize") [getText](getText "getText") [getNumber](getNumber "getNumber") [getArray](getArray "getArray")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getTextRaw&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getTextRaw&oldid=347409>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")
* [Command Group: Localization](offline_stub "Category:Command Group: Localization")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")