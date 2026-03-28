From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Returns mission end type and how it was ended or an empty array [] is mission was not ended.

Groups:
:   [Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   missionEnd

Return Value:
:   [Array](Array "Array") with [endType, failMission, isFailed] (or empty array if the mission is not ending):

    * endType : [String](String "String") - the ending that was passed to [failMission](failMission "failMission") or [endMission](endMission "endMission")
    * failMission: [Boolean](Boolean "Boolean") - [true](true "true") if the mission ended via [failMission](failMission "failMission"), [false](false "false") if via [endMission](endMission "endMission")
    * isFailed: [Boolean](Boolean "Boolean") - engine idea of how mission ended. For example if mission ended via [failMission](failMission "failMission") but the type of ending was not "Killed", *isFailed* is [false](false "false")

### Examples

Example 1:
:   <private> _endInfo [=](a___b) missionEnd;

Example 2:
:   missionEnd <params> ["_endType", "_failMission", "_isFailed"];

### Additional Information

See also:
:   [endMission](endMission "endMission") [failMission](failMission "failMission") [forceEnd](forceEnd "forceEnd")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=missionEnd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=missionEnd&oldid=377043>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")