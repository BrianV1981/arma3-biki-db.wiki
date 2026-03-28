From Bohemia Interactive Community

(Redirected from [BIS fnc StrategicMapAnimate](index "BIS fnc StrategicMapAnimate"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Animates a Strategic Map.

Execution:
:   [call](call "call")

Groups:
:   [Strategic](offline_stub "Category:Function Group: Strategic")

### Syntax

Syntax:
:   [target,time] spawn BIS_fnc_strategicMapAnimate

Parameters:
:   target: [Config](Config "Config") or [Position](Position "Position") - either config path to target group, or absolute position in format [x,y,z] or [x,y]
:   time: [Number](Number "Number") - commit time in seconds

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when animation is applied

### Examples

Example 1:
:   [<configFile> [>>](config_greater_greater_name) "CfgORBAT" [>>](config_greater_greater_name) "BIS" [>>](config_greater_greater_name) "B_1_A_1_2", 5] <spawn> BIS_fnc_strategicMapAnimate;

### Additional Information

See also:
:   [ORBAT Viewer](ORBAT_Viewer "ORBAT Viewer") [BIS_fnc_ORBATAddGroupOverlay](BIS_fnc_ORBATAddGroupOverlay "BIS fnc ORBATAddGroupOverlay") [BIS_fnc_ORBATAnimate](BIS_fnc_ORBATAnimate "BIS fnc ORBATAnimate") [BIS_fnc_ORBATConfigPreview](BIS_fnc_ORBATConfigPreview "BIS fnc ORBATConfigPreview") [BIS_fnc_ORBATGetGroupParams](BIS_fnc_ORBATGetGroupParams "BIS fnc ORBATGetGroupParams") [BIS_fnc_ORBATOpen](BIS_fnc_ORBATOpen "BIS fnc ORBATOpen") [BIS_fnc_ORBATRemoveGroupOverlay](BIS_fnc_ORBATRemoveGroupOverlay "BIS fnc ORBATRemoveGroupOverlay") [BIS_fnc_ORBATSetGroupFade](BIS_fnc_ORBATSetGroupFade "BIS fnc ORBATSetGroupFade") [BIS_fnc_ORBATSetGroupParams](BIS_fnc_ORBATSetGroupParams "BIS fnc ORBATSetGroupParams") [BIS_fnc_ORBATTooltip](BIS_fnc_ORBATTooltip "BIS fnc ORBATTooltip") [BIS_fnc_strategicMapMouseButtonClick](BIS_fnc_strategicMapMouseButtonClick "BIS fnc strategicMapMouseButtonClick")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_strategicMapAnimate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_strategicMapAnimate&oldid=349417>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strategic](offline_stub "Category:Function Group: Strategic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")