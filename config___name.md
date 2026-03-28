From Bohemia Interactive Community

(Redirected from [config / name](index "config / name"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the quotient of two numbers. If the divisor is 0 a *Division by zero* error is shown but the script does not stop and the result of such division is assumed to be 0.  
      
    Alternative syntax returns the [Config](Config "Config") entry with the given name (alias for [>>](config_greater_greater_name "config greater greater name"), slightly slower but with [higher precedence](Operators#Order_of_Precedence "Operators")).

Groups:
:   [Math](offline_stub "Category:Command Group: Math")[Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   a / b

Parameters:
:   a: [Number](Number "Number") - dividend
:   b: [Number](Number "Number") - divisor

Return Value:
:   [Number](Number "Number") - quotient

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

### Alternative Syntax

Syntax:
:   config / name

Parameters:
:   config: [Config](Config "Config")
:   name: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _result [=](a___b) 15 / 3; // result is 5

Example 2:
:   _cfgVehicles [=](a___b) <configFile> / "CfgVehicles"; // identical to configFile >> "CfgVehicles" (but the order of precedence)

### Additional Information

See also:
:   [Operators](Operators "Operators") [configFile](configFile "configFile") [missionConfigFile](missionConfigFile "missionConfigFile") [campaignConfigFile](campaignConfigFile "campaignConfigFile") [configName](configName "configName") [config >> name](config_greater_greater_name "config greater greater name") [count](count "count")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=a_/_b&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 01, 2014 - 00:02 (UTC)
:   (Arma 3 1.14) config / name can be composed to config >> name [String](String "String") or [Array](Array "Array") format via [BIS_fnc_configPath](BIS_fnc_configPath "BIS fnc configPath"). E.g.

    [<configFile> / "ATMineCrater" / "MissileCircleDust", ""] <call> <BIS_fnc_configPath>; // return: "configfile >> "ATMineCrater" >> "MissileCircleDust""
    [<configFile> / "ATMineCrater" / "MissileCircleDust", []] <call> <BIS_fnc_configPath>; // return: ["configfile","ATMineCrater","MissileCircleDust"]

Retrieved from "<https://community.bistudio.com/wiki?title=a_/_b&oldid=363979>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")