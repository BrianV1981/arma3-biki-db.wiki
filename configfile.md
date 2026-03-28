From Bohemia Interactive Community

(Redirected from [configfile](index "configfile"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return root of config entries hierarchy.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   configFile

Return Value:
:   [Config](Config "Config")

### Examples

Example 1:
:   _isMyClassActive [=](a___b) <isClass> (configFile [>>](config_greater_greater_name) "CfgPatches" [>>](config_greater_greater_name) "MyClass");

### Additional Information

See also:
:   [missionConfigFile](missionConfigFile "missionConfigFile") [campaignConfigFile](campaignConfigFile "campaignConfigFile")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=configFile&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jul 19, 2014 - 20:08 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24") It is recommended to use [configClasses](configClasses "configClasses") instead of [BIS_fnc_getCfgSubClasses](BIS_fnc_getCfgSubClasses "BIS fnc getCfgSubClasses") and [BIS_fnc_uniqueClasses](BIS_fnc_uniqueClasses "BIS fnc uniqueClasses") on subclasses collection or conditional selection.

    _faces [=](a___b) "true" <configClasses> (configFile [>>](config_greater_greater_name) "CfgFaces");
    // same as:
    _faces [=](a___b) (configfile [>>](config_greater_greater_name) "CfgFaces") <call> <BIS_fnc_getCfgSubClasses>;

    //Extract all animals:
    animals [=](a___b) "configName _x isKindOf 'animal'" <configClasses> (configFile [>>](config_greater_greater_name) "CfgVehicles");
    // same as:
    animals [=](a___b) [];
    [
    configFile [>>](config_greater_greater_name) "CfgVehicles",
    {
    <if> ((<configName> [_this](Magic_Variables#this)) <isKindOf> "animal") <then> {
    animals <set> [<count> animals, [_this](Magic_Variables#this)]
    }
    }
    ] <call> <BIS_fnc_uniqueClasses>;

    Return nested subclasses, currently still [BIS_fnc_returnChildren](BIS_fnc_returnChildren "BIS fnc returnChildren")

    // return all nested config classes
    [configFile [>>](config_greater_greater_name) "CfgFaces", 1, <true>, <true>] <call> <BIS_fnc_returnChildren>;

Retrieved from "<https://community.bistudio.com/wiki?title=configFile&oldid=369418>"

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