From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return root of mission [Description.ext](Description.ext "Description.ext") entries hierarchy.

    ⚠

    Since the introduction of the [Eden Editor](offline_stub "Category:Eden Editor"), scenario attributes can be configured in the editor itself, not only in the external Description.ext file.

    To access desired value independently on where it is stored, use the following commands:

    * [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue")
    * [getMissionConfig](getMissionConfig "getMissionConfig")

Groups:
:   [Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   missionConfigFile

Return Value:
:   [Config](Config "Config")

### Examples

Example 1:
:   <for> "_i" <from> 0 <to> (<count> paramsArray <-> 1) <do>
    {
    <missionNamespace> <setVariable> [<configName> ((missionConfigFile[/](a___b)"Params") <select> _i), paramsArray <select> _i];
    };

Example 2:
:   To define custom values in [description.ext](Description.ext "Description.ext"):

    ```
    class myMissionConfig
    {
    	class mySetup
    	{
    		myNumber = 3;
    		myArray[] = { 1, 2, 3 };
    		myText = "LOL";
    	};
    };
    ```

    To read defined custom values from a script:

    _myNumber [=](a___b) <getNumber> (missionConfigFile [>>](config_greater_greater_name) "myMissionConfig" [>>](config_greater_greater_name) "mySetup" [>>](config_greater_greater_name) "myNumber");
    _myArray [=](a___b) <getArray> (missionConfigFile [>>](config_greater_greater_name) "myMissionConfig" [>>](config_greater_greater_name) "mySetup" [>>](config_greater_greater_name) "myArray");
    _myText [=](a___b) <getText> (missionConfigFile [>>](config_greater_greater_name) "myMissionConfig" [>>](config_greater_greater_name) "mySetup" [>>](config_greater_greater_name) "myText");

### Additional Information

See also:
:   [configFile](configFile "configFile") [campaignConfigFile](campaignConfigFile "campaignConfigFile") [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue") [getMissionConfig](getMissionConfig "getMissionConfig") [getMissionPath](getMissionPath "getMissionPath")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=missionConfigFile&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Feb 17, 2015 - 16:46 (UTC)
:   missionConfigFile can be used to parse *mission.sqm* file data as well if it is included into [description.ext](Description.ext "Description.ext"):

    ```
    class MissionSQM
    {
    	#include "mission.sqm"
    };
    ```

    Then *mission.sqm* data can be accessed like this:

    <getNumber> (missionConfigFile [>>](config_greater_greater_name) "MissionSQM" [>>](config_greater_greater_name) "version"); // 12 - version param in mission.sqm

    (courtesy of [Master85](offline_stub "Special:Contributions/Master85"))

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Apr 27, 2018 - 20:39 (UTC)
:   If your [Description.ext](Description.ext "Description.ext") file is empty, [str](str "str") missionConfigFile may report an empty string instead of the path to the file. You have to put at least one entry into your config.  
    To get file path with [description.ext](Description.ext "Description.ext") to play sound via [playSound3D](playSound3D "playSound3D") (before [getMissionPath](getMissionPath "getMissionPath")):

    <private> _missionRootPath [=](a___b) <str> missionConfigFile <select> [0, <count> <str> missionConfigFile <-> 15];

Retrieved from "<https://community.bistudio.com/wiki?title=missionConfigFile&oldid=342131>"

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