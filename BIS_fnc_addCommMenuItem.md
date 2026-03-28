From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Add [communication menu](Arma_3__Communication_Menu "Arma 3: Communication Menu") to the given unit.
    The item will be available in the Communication menu and visualized in comm menu icon area.

Execution:
:   [call](call "call")

Groups:
:   [Communication Menu](offline_stub "Category:Function Group: Communication Menu")

### Syntax

Syntax:
:   [owner, itemClass, textArguments, expressionArguments, notification] call BIS_fnc_addCommMenuItem

Parameters:
:   **owner**: [Object](Object "Object") - object to which the item belongs
:   **itemClass**: [String](String "String") - CfgCommunicationMenu class
:   **textArguments**: [Anything](Anything "Anything") - (Optional) additional info to display in the text attribute. %1 will be replaced by the first array element, %2 with the second and so on.
:   **expressionArguments**: [Anything](Anything "Anything") - (Optional) similar to **textArguments**, just this time in the expression attribute.
:   **notification**: [String](String "String") - (Optional) notification class from CfgNotifications. Empty string will disabled the notification.

Return Value:
:   [Number](Number "Number") - item ID, used in [BIS_fnc_removeCommMenuItem](BIS_fnc_removeCommMenuItem "BIS fnc removeCommMenuItem")

### Examples

Example 1:
:   <private> _supportHeli [=](a___b) [<player>, "Support_Request_CAS_Heli"] <call> BIS_fnc_addCommMenuItem;
    _supportHeli [=](a___b) [<player>, "Support_Request_CAS_Heli", <nil>, <nil>, ""] <call> BIS_fnc_addCommMenuItem; // do not show notification

### Additional Information

See also:
:   [BIS_fnc_removeCommMenuItem](BIS_fnc_removeCommMenuItem "BIS fnc removeCommMenuItem") [Arma 3: Communication Menu](Arma_3__Communication_Menu "Arma 3: Communication Menu")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addCommMenuItem&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addCommMenuItem&oldid=376524>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Communication Menu](offline_stub "Category:Function Group: Communication Menu")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")