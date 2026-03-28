From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set a task's destination.

    ⓘ

    See [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework") for more information.

Execution:
:   [call](call "call")

Groups:
:   [Tasks](offline_stub "Category:Function Group: Tasks")

### Syntax

Syntax:
:   [taskName, destination] call BIS_fnc_taskSetDestination

Parameters:
:   taskName: [String](String "String")
:   destination: [Object](Object "Object"), [Array](Array "Array"), [Position](Position "Position") or [String](String "String") - task destination:

    * [Object](Object "Object") - task will be displayed on the object if player knows about it, otherwise it will be on estimated position or even hidden
    * [Array](Array "Array") format [object, forceRealPosition]:
      + object: [Object](Object "Object") - same as above
      + forceRealPosition: [Boolean](Boolean "Boolean") - whether or not the task will be on exact object position even if the player does not know about the object
    * [Position](Position "Position") - task will be on given positon
    * [String](String "String") - marker name. Task will be at markers current position (Won't update if marker was moved)

Return Value:
:   [String](String "String") - task ID

### Examples

Example 1:
:   ["BIS_task_01", [1337, 1337, 0]] <call> BIS_fnc_taskSetDestination;

### Additional Information

See also:
:   [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_taskSetDestination&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_taskSetDestination&oldid=347338>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Tasks](offline_stub "Category:Function Group: Tasks")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")