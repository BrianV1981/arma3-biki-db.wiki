From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns current state of the given AI unit, which could be one of the following:

    * "WAIT" - another plan is needed (current partial plan was done or is not present)
    * "INIT" - operative planing should start, endpoint is set
    * "INITFAILED" - init failed because data are not ready
    * "BUSY" - operative plan ready and valid
    * "OK" - completed whole strategic plan
    * "DELAY" - repeat search, usually when failed
    * "CARGO" - unit is in vehicle cargo, no planning needed
    * "STOPPING" - unit is stopping (usually because of getin/getout request/landing)
    * "REPLAN" - we have a plan, but we would like to search a new one
    * "STOPPED" - unit is stopped, no planning needed (also landed. Different from [stop](stop "stop") command)
    * "PLANNING" - operative planning pending

Groups:
:   [AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")

### Syntax

Syntax:
:   getUnitState unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [String](String "String") - unit state (see description)

### Examples

Example 1:
:   _state [=](a___b) getUnitState bob; //"WAIT"

### Additional Information

See also:
:   [disableAI](disableAI "disableAI") [enableAI](enableAI "enableAI") [checkAIFeature](checkAIFeature "checkAIFeature") [enableAIFeature](enableAIFeature "enableAIFeature") [vehicleMoveInfo](vehicleMoveInfo "vehicleMoveInfo") [expectedDestination](expectedDestination "expectedDestination")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getUnitState&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getUnitState&oldid=369978>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")