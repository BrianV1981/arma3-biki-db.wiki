From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.06") [1.06](offline_stub "Category:Introduced with Arma 3 version 1.06")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Deletes given task.

    ⓘ

    See [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework").

Execution:
:   [call](call "call")

Groups:
:   [Tasks](offline_stub "Category:Function Group: Tasks")

### Syntax

Syntax:
:   [taskID, owner, removeFromJIP] call BIS_fnc_deleteTask

Parameters:
:   taskID: [String](String "String") - ID of the task
:   owner: [String](String "String") - (Optional) owner of the task. Can be:

    * [Boolean](Boolean "Boolean") - true to use all playable units
    * [Object](Object "Object") - specific object
    * [Group](Group "Group") - all objects in the group
    * [Side](Side "Side") - all objects of the given side
    * [Array](Array "Array") - collection of above types

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   removeFromJIP: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to also remove task from JIP queue

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["task_1"] <call> BIS_fnc_deleteTask;

Example 2:
:   ["task_1", <west>] <call> BIS_fnc_deleteTask;

Example 3:
:   ["task_1", [<west>, <player>, <group> soldier]] <call> BIS_fnc_deleteTask;

### Additional Information

See also:
:   [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_deleteTask&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_deleteTask&oldid=364798>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.06](offline_stub "Category:Introduced with Arma 3 version 1.06")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Tasks](offline_stub "Category:Function Group: Tasks")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")