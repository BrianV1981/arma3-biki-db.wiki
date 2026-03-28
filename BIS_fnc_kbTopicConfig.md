From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Reads the [configs](Config "Config") to return a matching config [>>](config_greater_greater_name "config greater greater name") [CfgSentences](Description.ext#CfgSentences "Description.ext") [>>](config_greater_greater_name "config greater greater name") missionName [>>](config_greater_greater_name "config greater greater name") topic entry.

    ⓘ

    [Configs](Config "Config") are checked in that order: [configFile](configFile "configFile"), [campaignConfigFile](campaignConfigFile "campaignConfigFile"), [missionConfigFile](missionConfigFile "missionConfigFile").

    ⚠

    This function is intended to be used by [BIS_fnc_kbTell](BIS_fnc_kbTell "BIS fnc kbTell") only.

Execution:
:   [call](call "call")

Groups:
:   [Conversations](offline_stub "Category:Function Group: Conversations")

### Syntax

Syntax:
:   [missionName, topic] call BIS_fnc_kbTopicConfig

Parameters:
:   missionName: [String](String "String")
:   topic: [String](String "String")

Return Value:
:   [Config](Config "Config") - the topic's config entry. [nil](nil "nil") on error or not found

### Examples

Example 1:
:   <private> _configTopic [=](a___b) ["missionName", "topic"] <call> BIS_fnc_kbTopicConfig;

### Additional Information

See also:
:   [Conversations](Conversations "Conversations") [BIS_fnc_kbTell](BIS_fnc_kbTell "BIS fnc kbTell")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_kbTopicConfig&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_kbTopicConfig&oldid=364464>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Conversations](offline_stub "Category:Function Group: Conversations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")