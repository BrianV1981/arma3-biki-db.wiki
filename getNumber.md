From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Extract number from config entry.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   getNumber config

Parameters:
:   config: [Config](Config "Config")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _value [=](a___b) getNumber (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) "Thing" [>>](config_greater_greater_name) "maxSpeed");

### Additional Information

See also:
:   [configFile](configFile "configFile") [a / b](a___b "a / b") [configName](configName "configName") [count](count "count") [getArray](getArray "getArray") [getText](getText "getText") [inheritsFrom](inheritsFrom "inheritsFrom") [isArray](isArray "isArray") [isClass](isClass "isClass") [isNumber](isNumber "isNumber") [isText](isText "isText") [select](select "select")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getNumber&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Donnervogel](offline_stub "User:Donnervogel") - [c](offline_stub "Special:Contributions/Donnervogel")
:   Posted on Mar 03, 2007 - 04:45 (UTC)
:   Use getNumber to get [boolean](Boolean "Boolean") values from a config entry. 1 equals [true](true "true"), 0 equals [false](false "false").

[Loki](offline_stub "User:Loki (page does not exist)") - [c](offline_stub "Special:Contributions/Loki")
:   Posted on Sep 13, 2011 - 00:44 (UTC)
:   With an not existing entry, getNumber returns 0.

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 28, 2014 - 07:53 (UTC)
:   (Arma 3 1.14), It's recommended to use [BIS_fnc_getCfgData](BIS_fnc_getCfgData "BIS fnc getCfgData") or [BIS_fnc_returnConfigEntry](BIS_fnc_returnConfigEntry "BIS fnc returnConfigEntry") to get variable cfg data rather than conditioning via [isNumber](isNumber "isNumber"), [isText](isText "isText"), [isArray](isArray "isArray"), getNumber, [getText](getText "getText") and [getArray](getArray "getArray") combination.   
    Traditional workaround:

    <private> _cfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type";
    <switch> (<true>) <do>
    {
    <case> (<isNumber> _cfg)[:](a___b) { getNumber _cfg };
    <case> (<isText> _cfg)[:](a___b) { <getText> _cfg };
    <case> (<isArray> _cfg)[:](a___b) { <getArray> _cfg };
    <default> { <nil> };
    };

    **Recommended workaround:**

    (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type") <call> <BIS_fnc_getCfgData>;

    To return default value once entry was not found, we can use [BIS_fnc_returnConfigEntry](BIS_fnc_returnConfigEntry "BIS fnc returnConfigEntry") instead of [BIS_fnc_getCfgData](BIS_fnc_getCfgData "BIS fnc getCfgData").

    [(<configFile> [>>](config_greater_greater_name) "CannonFire" [>>](config_greater_greater_name) "LightExp"),"lifeTime",0] <call> <BIS_fnc_returnConfigEntry>; // 0.5

    To compose collected [Number](Number "Number") into [Array](Array "Array"), use [BIS_fnc_getCfgDataArray](BIS_fnc_getCfgDataArray "BIS fnc getCfgDataArray") instead.

    (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type") <call> <BIS_fnc_getCfgDataArray>;

    To retype collected [Number](Number "Number") into [Boolean](Boolean "Boolean"), use [BIS_fnc_getCfgDataBool](BIS_fnc_getCfgDataBool "BIS fnc getCfgDataBool"). Anything bigger than 0 is true, otherwise false.

    (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _SomeAddonClassName [>>](config_greater_greater_name) "DestructionEffects" [>>](config_greater_greater_name) "Smoke1" [>>](config_greater_greater_name) "type") <call> <BIS_fnc_getCfgDataBool>;

Retrieved from "<https://community.bistudio.com/wiki?title=getNumber&oldid=322306>"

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