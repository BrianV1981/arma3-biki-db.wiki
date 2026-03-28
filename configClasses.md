From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")

Hover & click on the images for description

### Description

Description:
:   Returns an array of config entries which meet criteria in condition code. Command iterates through all available config sub classes of the given config class. Current looked at config is stored in _x variable (similar to alternative [count](count "count") command implementation). Condition has to return [true](true "true") in order for the looked at config to be added to the resulting array. Slightly faster than [configProperties](configProperties "configProperties"), but doesn't account for config properties or inherited entries.

    ⚠

    * The condition code passed to configClasses should only be used for **simple filter expressions** and nothing more
    * Do not use "[isClass](isClass "isClass") [_x](Magic_Variables#x "Magic Variables")" in the condition. The engine does this check already
    * Arma 3 v2.02 brought specific engine optimisations for the following conditions:
      + "[true](true "true")"
      + "[getNumber](getNumber "getNumber") ([_x](Magic_Variables#x "Magic Variables") >> 'scope') > 0"

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   condition configClasses config

Parameters:
:   condition: [String](String "String")
:   config: [Config](Config "Config")

Return Value:
:   [Array](Array "Array") of [Configs](Config "Config")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   configClasses [config, depth, includeInherited, allSubclasses, classNames]

Parameters:
:   config: [Config](Config "Config") - target config
:   depth: [Number](Number "Number") - how many levels of subclasses to go deep
:   includeInherited: [Boolean](Boolean "Boolean") - [true](true "true") to look through inherited classes
:   allSubclasses: [Boolean](Boolean "Boolean") - [true](true "true") to return all subclasses, [false](false "false") - to return only the last tier.
:   classNames: [Boolean](Boolean "Boolean") - (Optional, default: [false](false "false")) when [true](true "true") class names [Strings](String "String") are returned, when [false](false "false") - [Configs](Config "Config") are returned.

Return Value:
:   [Array](Array "Array") of [Configs](Config "Config") or [Strings](Strings "Strings"), which represent class names.

### Examples

Example 1:
:   collect all CfgVehicles configs:

    _configs [=](a___b) "true" configClasses (<configFile> [>>](config_greater_greater_name) "CfgVehicles");

Example 2:
:   Return all classes that can transport 10 and more soldiers:

    _transporters [=](a___b) "getNumber (_x >> 'transportSoldier') >= 10" configClasses (<configFile> [>>](config_greater_greater_name) "CfgVehicles");

Example 3:
:   Return all classes that inherit from 'RscText':

    <hint> <str> ("inheritsFrom _x == (configFile >> 'RscText')" configClasses <configFile>);

Example 4:
:   Return children:

    configClasses [<configFile> [>>](config_greater_greater_name) "CfgGroups", 0, <true>, <true>, <true>]
    //Returns ["West","East","Indep","Empty"]

### Additional Information

See also:
:   [Config](Config "Config") [configFile](configFile "configFile") [missionConfigFile](missionConfigFile "missionConfigFile") [configProperties](configProperties "configProperties") [configHierarchy](configHierarchy "configHierarchy") [BIS_fnc_returnChildren](BIS_fnc_returnChildren "BIS fnc returnChildren")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=configClasses&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Iceman77](offline_stub "User:Iceman77") - [c](offline_stub "Special:Contributions/Iceman77")
:   Posted on Oct 19, 2014 - 12:24 (UTC)
:   A fantastic way to filter stuff. eg:

    // create an array of west vehicles and spawn then in front of the player in rows of 5
    <private> ["_cfgArray", "_xPos", "_yPos", "_veh"];
    _cfgArray [=](a___b) "(
    (getNumber (_x >> 'scope') >= 2) &&
    {
    getNumber (_x >> 'side') == 1 &&
    { getText (_x >> 'vehicleClass') in ['Armored', 'Car', 'Air'] }
    }
    )" configClasses (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
    _xPos [=](a___b) 0;
    _yPos [=](a___b) 0;
    {
    _yPos [=](a___b) _yPos [+](_) 20;
    _veh [=](a___b) <createVehicle> [(<configName> [_x](Magic_Variables#x)), <player> <modelToWorld> [_xPos, _yPos, 0], [], 0, "NONE"];
    <if> (_yPos [>=](a_greater__b) 100) <then>
    {
    _yPos [=](a___b) 0;
    _xPos [=](a___b) _xPos [+](_) 20;
    };
    } <forEach> _cfgArray;

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on May 28, 2016 - 20:28 (UTC)
:   configClasses does not account for inherited subclasses, use [configProperties](configProperties "configProperties") with [isClass](isClass "isClass") filter instead

    <configProperties> [_config, "isClass _x", <true>];

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on May 28, 2017 - 09:18 (UTC)
:   this will get a list of ALL locations on the currently loaded world

    ( "true" configClasses (<configFile> [>>](config_greater_greater_name) "CfgWorlds" [>>](config_greater_greater_name) <worldName> [>>](config_greater_greater_name) "names" ) ) <apply> {
    // change each config entry into a location
    <nearestLocation> [
    <getArray> ( [_x](Magic_Variables#x) [>>](config_greater_greater_name) "position" ),
    <getText> ( [_x](Magic_Variables#x) [>>](config_greater_greater_name) "type" )
    ]
    };

Retrieved from "<https://community.bistudio.com/wiki?title=configClasses&oldid=377080>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")