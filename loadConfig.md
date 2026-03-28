From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Loads the given file as a [Config](Config "Config"), allowing easy processing of the config file contents using commands such as [configClasses](configClasses "configClasses"), [configProperties](configProperties "configProperties"), [>>](config_greater_greater_name "config greater greater name"), etc. It can load [.rvmat](Rvmat_File_Format "Rvmat File Format"), .bisurf, [.cpp](CPP_File_Format "CPP File Format"), [.bin](BIN_File_Formats "BIN File Formats"), [.sqm](Mission.sqm "Mission.sqm"), and [description.ext](Description.ext "Description.ext") files (both binarized and unbinarized configs are supported).

    ⚠

    * Config loading can be very slow; the config should only be loaded once and cached, e.g in a [HashMap](HashMap "HashMap") of File Path → Config pairs (see [Example 3](#Example_3)).
    * It is advised to store the generated config in a variable, otherwise it will get destroyed if it is not being referenced directly (see [Example 2](#Example_2)).

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   loadConfig path

Parameters:
:   path: [String](String "String") - path to the file, which should be in a valid config format.

Return Value:
:   [Config](Config "Config") - loaded config. Returns [configNull](configNull "configNull") if the file doesn't exist.

### Examples

Example 1:
:   <private> _cfg [=](a___b) loadConfig "a3\data_f\default_super.rvmat"; // note: very slow! ~0.1200 ms on tested system
    <getText> (_cfg [>>](config_greater_greater_name) "Stage2" [>>](config_greater_greater_name) "uvSource");

Example 2:
:   // INCORRECT - the config is destroyed after the first operator >> accesses it
    <getNumber> (loadConfig "mission.sqm" [>>](config_greater_greater_name) "ScenarioData" [>>](config_greater_greater_name) "respawnDelay");
    // CORRECT - the config is destroyed only when the variable _cfg is destroyed
    _cfg [=](a___b) loadConfig "mission.sqm";
    <getNumber> (_cfg [>>](config_greater_greater_name) "ScenarioData" [>>](config_greater_greater_name) "respawnDelay");

Example 3:
:   // using a hashmap to cache loaded configs, since loading configs is very slow and should be done once.
    <private> _fnc_loadConfig [=](a___b) {
    <params> ["_path"];
    // initialize cache if not initialized yet
    <if> (<isNil> "TAG_configCache") <then>
    {
    TAG_configCache [=](a___b) <createHashMap>;
    };
    <private> _cfg [=](a___b) TAG_configCache <getOrDefault> [_path, <configNull>];
    // if path doesn't exist in the cache or cfg is null, load the config
    <if> (<isNull> _cfg) <then>
    {
    _cfg [=](a___b) loadConfig _path;
    TAG_configCache <set> [_path, _cfg];
    };
    _cfg;
    };
    // the first call will be slow (~0.1200 ms), but subsequent calls are fast (~0.0050 ms)
    ["a3\data_f\default_super.rvmat"] <call> _fnc_loadConfig;

Example 4:
:   // converting a config into hashmap
    <private> _fnc_convertClass [=](a___b) {
    <params> ["_cfgClass"];
    <private> _result [=](a___b) <createHashMap>;
    <private> _props [=](a___b) <configProperties> [_cfgClass, "true", <true>];
    // note: Hashmaps are case-sensitive so configName cases have to be consistent (e.g. all lowercase)
    {
    <if> (<isNumber> [_x](Magic_Variables#x)) <then> { _result <set> [<toLowerANSI> <configName> [_x](Magic_Variables#x), <getNumber> [_x](Magic_Variables#x)]; <continue>; };
    <if> (<isText> [_x](Magic_Variables#x)) <then> { _result <set> [<toLowerANSI> <configName> [_x](Magic_Variables#x), <getText> [_x](Magic_Variables#x)]; <continue>; };
    <if> (<isArray> [_x](Magic_Variables#x)) <then> { _result <set> [<toLowerANSI> <configName> [_x](Magic_Variables#x), <getArray> [_x](Magic_Variables#x)]; <continue>; };
    } <forEach> _props;
    <private> _classes [=](a___b) "true" <configClasses> _cfgClass;
    {
    _result <set> [<toLowerANSI> <configName> [_x](Magic_Variables#x), [_x](Magic_Variables#x) <call> _fnc_convertClass];
    } <forEach> _classes;
    _result;
    };
    <private> _cfg [=](a___b) loadConfig "mission.sqm";
    <private> _cfgMap [=](a___b) _cfg <call> _fnc_convertClass;
    // the following expression is similar to getNumber(_cfg >> "EditorData" >> "moveGridStep")
    // note that all strings are lowercase (which is how they were stored in hashmap)
    _cfgMap <get> "editordata" <get> "movegridstep";

### Additional Information

See also:
:   [loadFile](loadFile "loadFile") [>>](config_greater_greater_name "config greater greater name") [configFile](configFile "configFile") [configClasses](configClasses "configClasses") [isText](isText "isText") [isNumber](isNumber "isNumber") [isArray](isArray "isArray") [isClass](isClass "isClass") [configName](configName "configName") [getText](getText "getText") [getNumber](getNumber "getNumber") [getArray](getArray "getArray")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=loadConfig&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Mar 22, 2022 - 09:14 (UTC)
:   When trying to load a terrain surface name, like you get from Ammo Eventhandlers when you hit the terrain, you can simply use

    <private> _config [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgSurfaces" [>>](config_greater_greater_name) _surfaceName;

    You can recognize surface names by them not having any \ path separators in them, they usually start with gdt, for example "gdtvrsurface01".

Retrieved from "<https://community.bistudio.com/wiki?title=loadConfig&oldid=341399>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")