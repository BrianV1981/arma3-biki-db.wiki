From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Make a list of units use any *chat command ([groupChat](groupChat "groupChat"), [vehicleChat](vehicleChat "vehicleChat"), [sideChat](sideChat "sideChat"), [commandChat](commandChat "commandChat"), [globalChat](globalChat "globalChat")).

Execution:
:   [call](call "call")

Groups:
:   [Modules](offline_stub "Category:Function Group: Modules")

### Syntax

Syntax:
:   [logic, units, isActivated] call BIS_fnc_moduleChat

Parameters:
:   logic: [Object](Object "Object") the logic. Possible [setVariable](setVariable "setVariable") parameters:

    * "Text": [String](String "String") - the text to be sent
    * "Channel": [String](String "String") - (Optional, default "0") a number **as a string**:
      + "0": [groupChat](groupChat "groupChat")
      + "1": [vehicleChat](vehicleChat "vehicleChat")
      + "2": [sideChat](sideChat "sideChat")
      + "3": [commandChat](commandChat "commandChat")
      + "4": [globalChat](globalChat "globalChat")
:   units: [Array](Array "Array") of [Objects](Object "Object") - list of chatting units
:   isActivated: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if [true](true "true"), the module is activated and chat is send. [false](false "false") disables the module

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done, even if *isActivated* equals [false](false "false")

### Examples

Example 1:
:   myLogic <setVariable> ["Channel", "2"];
    myLogic <setVariable> ["Text", "Hello everyone, this is side chat!"];
    [myLogic, [<player>], <true>] <call> BIS_fnc_moduleChat;

### Additional Information

See also:
:   [groupChat](groupChat "groupChat") [vehicleChat](vehicleChat "vehicleChat") [sideChat](sideChat "sideChat") [commandChat](commandChat "commandChat") [globalChat](globalChat "globalChat") [systemChat](systemChat "systemChat")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_moduleChat&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_moduleChat&oldid=328357>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Modules](offline_stub "Category:Function Group: Modules")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")