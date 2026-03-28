From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns base entry of config entry.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   inheritsFrom config

Parameters:
:   config: [Config](Config "Config")

Return Value:
:   [Config](Config "Config")

### Examples

Example 1:
:   _base [=](a___b) inheritsFrom (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Car"); // returns "LandVehicle" Config entry

Example 2:
:   [![inheritsFrom.jpg](/wikidata/images/thumb/a/a4/inheritsFrom.jpg/300px-inheritsFrom.jpg)](offline_stub)

    Print parent tree of given config class:

    fnc_printParents [=](a___b)
    {
    <disableSerialization>;
    <if> ([!](__a)<isClass> [_this](Magic_Variables#this)) <exitWith> { <hint> "Argument is not a config Class" };
    <private> _parents [=](a___b) [];
    <while> { [!](__a)<isNull> [_this](Magic_Variables#this) } <do>
    {
    _parents <pushBack> <configName> [_this](Magic_Variables#this);
    [_this](Magic_Variables#this) [=](a___b) inheritsFrom [_this](Magic_Variables#this);
    };
    <reverse> _parents;
    <private> _tv [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty" <ctrlCreate> ["RscTree", -1];
    _tv <ctrlSetPosition> [0,0,1,1];
    _tv <ctrlSetBackgroundColor> [0,0,0,0.5];
    _tv <ctrlCommit> 0;
    <private> _path [=](a___b) [];
    {
    _tv <tvAdd> [_path, [_x](Magic_Variables#x)];
    _path <pushBack> 0;
    }
    <forEach> _parents;
    <tvExpandAll> _tv;
    };
    // Example:
    (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) <typeOf> <player>) <call> fnc_printParents;

### Additional Information

See also:
:   [configFile](configFile "configFile") [a / b](a___b "a / b") [configName](configName "configName") [count](count "count") [getArray](getArray "getArray") [getText](getText "getText") [getNumber](getNumber "getNumber") [isArray](isArray "isArray") [isClass](isClass "isClass") [isNumber](isNumber "isNumber") [isText](isText "isText") [select](select "select") [configHierarchy](configHierarchy "configHierarchy") [isKindOf](isKindOf "isKindOf")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inheritsFrom&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 02, 2014 - 17:11 (UTC)
:   (A3 1.14) Use [BIS_fnc_returnParents](BIS_fnc_returnParents "BIS fnc returnParents") if a parents' collection of the given entry is needed.

    [<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Land_Atm_02_F", <true>] <call> <BIS_fnc_returnParents>;
    // return: ["Land_Atm_02_F", "House_Small_F", "House_F", "House", "HouseBase", "NonStrategic", "Building", "Static", "All"]

    Not all entries have parent, and please differ parents from path.

    inheritsFrom (<configFile> [>>](config_greater_greater_name) "CfgUIColors" [>>](config_greater_greater_name) "IGUI" [>>](config_greater_greater_name) "Presets" [>>](config_greater_greater_name) "PresetA1" [>>](config_greater_greater_name) "Variables");
    // return: Nothing

Retrieved from "<https://community.bistudio.com/wiki?title=inheritsFrom&oldid=349770>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")