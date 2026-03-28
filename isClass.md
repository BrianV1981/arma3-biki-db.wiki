From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Check if config entry represents config class.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   isClass config

Parameters:
:   config: [Config](Config "Config")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _ok [=](a___b) isClass (<configFile> [>>](config_greater_greater_name) "CfgVehicles");

    Result is [true](true "true").

### Additional Information

See also:
:   [configFile](configFile "configFile") [a / b](a___b "a / b") [configName](configName "configName") [count](count "count") [getArray](getArray "getArray") [getText](getText "getText") [getNumber](getNumber "getNumber") [inheritsFrom](inheritsFrom "inheritsFrom") [isArray](isArray "isArray") [isNumber](isNumber "isNumber") [isText](isText "isText") [select](select "select")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isClass&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Mar 02, 2007 - 01:17 (UTC)
:   This command allows you to check for the presence of an addon.
    isClass (configFile >> "cfgVehicles" >> "MyCustomCar")
    will return [true](true "true") if the addon "MyCustomCar" is installed, and [false](false "false") if it is not installed.
    *You will have to know under which class the addon is categorized (in this case "cfgVehicles") to be able to use the right config path.*

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 31, 2014 - 15:45 (UTC)
:   (Arma 3 ver 1.14) According to BI Dev Karel Mořický, [BIS_fnc_getCfgIsClass](BIS_fnc_getCfgIsClass "BIS fnc getCfgIsClass") provides a comfortable workaround with custom config under description.ext compared with isClass.
    (But as a function created specifically for A3 campaign, it is in no way intended as a replacement for isClass.
    So it is not suggested to use it for [configFile](configFile "configFile") classes. But isClass instead.)
    E.g.

    ["Something1", "Something2", "Something3"] <call> <BIS_fnc_getCfgIsClass>; // same as isClass (missionConfigFile >> "Something1" >> "Something2" >> "Something3")

Retrieved from "<https://community.bistudio.com/wiki?title=isClass&oldid=341206>"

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