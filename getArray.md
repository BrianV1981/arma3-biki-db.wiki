From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Extract array from config entry.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   getArray config

Parameters:
:   config: [Config](Config "Config")

Return Value:
:   [Array](Array "Array") of [Anything](Anything "Anything")

### Examples

Example 1:
:   _array [=](a___b) getArray (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Thing" [>>](config_greater_greater_name) "threat");

### Additional Information

See also:
:   [configFile](configFile "configFile") [a / b](a___b "a / b") [configName](configName "configName") [count](count "count") [getText](getText "getText") [getNumber](getNumber "getNumber") [inheritsFrom](inheritsFrom "inheritsFrom") [isArray](isArray "isArray") [isClass](isClass "isClass") [isNumber](isNumber "isNumber") [isText](isText "isText") [select](select "select")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 28, 2014 - 07:52 (UTC)
:   (Arma 3 1.14) It's recommended to use [BIS_fnc_getCfgData](BIS_fnc_getCfgData "BIS fnc getCfgData") or [BIS_fnc_returnConfigEntry](BIS_fnc_returnConfigEntry "BIS fnc returnConfigEntry") to get variable cfg data rather than conditioning via [isNumber](isNumber "isNumber"), [isText](isText "isText"), [isArray](isArray "isArray"), [getNumber](getNumber "getNumber"), [getText](getText "getText") and getArray combination.  
    Traditional workaround:

    _cfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type";
    <switch> ( <true> ) <do>
    {
    <case> (<isNumber> _cfg)[:](a___b) {<getNumber> _cfg};
    <case> (<isText> _cfg)[:](a___b) {<getText> _cfg};
    <case> (<isArray> _cfg)[:](a___b) {getArray _cfg;};
    <default> { <nil> };
    };

    **Recommended workaround:**

    (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type") <call> <BIS_fnc_getCfgData>;

    To return default value once entry was not found, we can use [BIS_fnc_returnConfigEntry](BIS_fnc_returnConfigEntry "BIS fnc returnConfigEntry") instead of [BIS_fnc_getCfgData](BIS_fnc_getCfgData "BIS fnc getCfgData").

    [(<configFile> [>>](config_greater_greater_name) "CannonFire" [>>](config_greater_greater_name) "LightExp"),"lifeTime",0] <call> <BIS_fnc_returnConfigEntry>; // 0.5

[demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/demellion")
:   Posted on Jan 12, 2018 - 19:48 (UTC)
:   There is special behaviour if you try to read a description.ext config entry [Array](Array "Array") that contains a [Boolean](Boolean "Boolean").  
    Getting array in **MP** will result in [Number](Number "Number"), while **SP** will return [String](String "String").

    // SP with false in array
    getArray (<missionConfigFile> [>>](config_greater_greater_name) "someClass" [>>](config_greater_greater_name) "someArray") // -> "false"
    // MP with false in array
    getArray (<missionConfigFile> [>>](config_greater_greater_name) "someClass" [>>](config_greater_greater_name) "someArray") // -> 0

Retrieved from "<https://community.bistudio.com/wiki?title=getArray&oldid=377159>"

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