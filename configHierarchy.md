From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

Hover & click on the images for description

### Description

Description:
:   Returns hierarchy of the given config class. Just like with [inheritsFrom](inheritsFrom "inheritsFrom"), only complete config classes are supported (before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")). Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22"), an alt syntax is added, which allows to return parents identical to [BIS_fnc_returnParents](BIS_fnc_returnParents "BIS fnc returnParents") (see Example 2)

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   configHierarchy config

Parameters:
:   config: [Config](Config "Config") - target config

Return Value:
:   [Array](Array "Array") of [Configs](Config "Config") - ordered from parent to child

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   configHierarchy [config, classesOnly, includeBases, reversedOrder, configNames]

Parameters:
:   config: [Config](Config "Config") - target config
:   classesOnly: [Boolean](Boolean "Boolean") - when [true](true "true"), only classes are included in output and not properties
:   includeBases: [Boolean](Boolean "Boolean") - when [true](true "true"), returned parents will include base classes (see description)
:   reversedOrder: [Boolean](Boolean "Boolean") - when [true](true "true"), the return order is from child to parent
:   configNames: (Optional) [Boolean](Boolean "Boolean") - when [true](true "true"), the return is [Array](Array "Array") of [Strings](String "String"), when [false](false "false") - [Array](Array "Array") of [Configs](Config "Config"). Default: [false](false "false")

Return Value:
:   [Array](Array "Array") of [Configs](Config "Config") or [Strings](String "String") - Strings represent config names

### Examples

Example 1:
:   _hierarchy [=](a___b) configHierarchy (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Car");
    // Returns [bin\config.bin, bin\config.bin/CfgVehicles, bin\config.bin/CfgVehicles/Car]

Example 2:
:   _bis_fnc_returnParents [=](a___b) configHierarchy [<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Land_FirePlace_F", <true>, <true>, <true>, <true>];
    // Returns ["Land_FirePlace_F","House_F","House","HouseBase","NonStrategic","Building","Static","All"]

### Additional Information

See also:
:   [configClasses](configClasses "configClasses") [configProperties](configProperties "configProperties") [missionConfigFile](missionConfigFile "missionConfigFile") [campaignConfigFile](campaignConfigFile "campaignConfigFile") [a / b](a___b "a / b") [config >> name](config_greater_greater_name "config greater greater name") [configName](configName "configName") [count](count "count") [getArray](getArray "getArray") [getText](getText "getText") [getNumber](getNumber "getNumber") [inheritsFrom](inheritsFrom "inheritsFrom") [isArray](isArray "isArray") [isClass](isClass "isClass") [isNumber](isNumber "isNumber") [isText](isText "isText") [select](select "select") [isKindOf](isKindOf "isKindOf") [BIS_fnc_returnParents](BIS_fnc_returnParents "BIS fnc returnParents")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=configHierarchy&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=configHierarchy&oldid=377081>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")