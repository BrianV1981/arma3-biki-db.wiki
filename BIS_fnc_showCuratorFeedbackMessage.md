From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Show feedback message when illegal operation is attempted in curator interface.  

    |  |  |
    | --- | --- |
    | **Interface**   * **000**: Cannot exit Zeus interface * **003**: Cannot move camera outside the camera area   **Placing**   * **101**: Placing objects is not available * **102**: Insufficient resources * **103**: Selected position is not in an editing area   **Placing waypoints**   * **201**: Placing waypoints is not available * **206**: No objects, groups or waypoints selected   **Editing**   * **301**: Editing entities is not available * **303**: Selected position is not inside editing area * **304**: One of the selected entities is not in an editing area * **307**: Players cannot be edited * **308**: The vehicle is full | **Deleting**   * **401**: Deleting entities is not available * **404**: One of the selected objects is not in an editing area * **405**: One of selected vehicles has non-editable crew in it * **407**: Players cannot be deleted   **Destroying**   * **501**: Destroying entities is not available * **504**: One of the selected objects is not in an editing area * **505**: One of the selected vehicles has non-editable crew in it * **506**: No objects selected * **507**: Players cannot be destroyed   **Syncing**   * **609**: At least one AI unit has to be present in synchronization * **610**: Cannot change player side (typo: *"changle"*) |

Execution:
:   [call](call "call")

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

### Syntax

Syntax:
:   [curator, messageInfo] call BIS_fnc_showCuratorFeedbackMessage

Parameters:
:   curator: [Object](Object "Object") - *not used*
:   messageInfo: [Number](Number "Number") or [String](String "String") - error ID, or text message to be displayed

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   [<objNull>, 404] <call> BIS_fnc_showCuratorFeedbackMessage;

Example 2:
:   [<objNull>, "You can't do that!"] <call> BIS_fnc_showCuratorFeedbackMessage;

### Additional Information

See also:
:   [BIS_fnc_curatorHint](BIS_fnc_curatorHint "BIS fnc curatorHint")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_showCuratorFeedbackMessage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_showCuratorFeedbackMessage&oldid=338635>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")