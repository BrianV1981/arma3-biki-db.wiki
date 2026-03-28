From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks whether the given object or type is (a subtype) of the given type.  
    While [Syntax 1](#Syntax_1) and [Syntax 2](#Syntax_2) only support **CfgVehicles**, [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")**CfgAmmo** and **CfgNonAIVehicles**, [Syntax 3](#Syntax_3) can be used with any config, including the [mission config](missionConfigFile "missionConfigFile").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax 1

Syntax:
:   object isKindOf typeName

Parameters:
:   object: [Object](Object "Object")
:   typeName: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean")

### Syntax 2

Syntax:
:   class1 isKindOf class2

Parameters:
:   class1: [String](String "String")
:   class2: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.48") [1.48](offline_stub "Category:Introduced with Arma 3 version 1.48")

### Syntax 3

Syntax:
:   class1 isKindOf [class2, targetConfig]

Parameters:
:   class1: [String](String "String")
:   class2: [String](String "String")
:   targetConfig: [Config](Config "Config")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <vehicle> <player> isKindOf "Tank";

Example 2:
:   "BMP2" isKindOf "Tank";

Example 3:
:   <currentWeapon> <player> isKindOf ["Rifle", <configFile> [>>](config_greater_greater_name) "CfgWeapons"];

Example 4:
:   <private> _isSoldier [=](a___b) <player> isKindOf "CAManBase";

### Additional Information

See also:
:   [typeOf](typeOf "typeOf") [countType](countType "countType") [inheritsFrom](inheritsFrom "inheritsFrom") [configHierarchy](configHierarchy "configHierarchy")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isKindOf&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Apr 23, 2007 - 16:34 (UTC)
:   This command can be used on the whole [hierarchical class tree](ArmA__CfgVehicles "ArmA: CfgVehicles") (i.e. when checking a [HMMWV](ArmA__Vehicles#Wheeled "ArmA: Vehicles"), one could test for "HMMWV50", "Car", "LandVehicle", etc., all of which would return [true](true "true").)

[James](offline_stub "User:James") - [c](offline_stub "Special:Contributions/James")
:   Posted on Jun 16, 2015 - 17:54 (UTC)
:   In case you cannot use isKindOf because of the reasons stated, just use [BIS_fnc_returnParents](BIS_fnc_returnParents "BIS fnc returnParents") with class names as return value:

    _isKindOf [=](a___b) "Rifle" <in> [<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) "BWA3_G36K", <true>] <call> <BIS_fnc_returnParents>; // is true

[Basstard](offline_stub "User:Basstard (page does not exist)") - [c](offline_stub "Special:Contributions/Basstard")
:   Posted on Sep 06, 2015 - 22:21 (UTC)
:   In Arma 3 isKindOf works well with CfgWeapons and CfgMagazines using the syntax from example 3.  
    It should be prefered to James' solution as it performs more than 25x faster. Tested in debug console with the following code snippets:

    "CA_Magazine" <in> ([<configFile> [>>](config_greater_greater_name) "CfgMagazines" [>>](config_greater_greater_name) "HandGrenade", <true>] <call> <BIS_fnc_returnParents>); // 0.12111 ms
    "HandGrenade" isKindOf ["CA_Magazine", <configFile> [>>](config_greater_greater_name) "CfgMagazines"]; // 0.00439453 ms

    When checking in [CfgVehicles](CfgVehicles "CfgVehicles") the syntax from [Example 2](#Example_2) performs a little faster.

Retrieved from "<https://community.bistudio.com/wiki?title=isKindOf&oldid=341247>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")