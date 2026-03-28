From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set task parameters.
      
    Create the task when it doesn't exist.

    ⓘ

    See [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework") for more information.

Execution:
:   [call](call "call")

Groups:
:   [Tasks](offline_stub "Category:Function Group: Tasks")

### Syntax

Syntax:
:   [taskId, target, description, (destination, state, priority, showNotification, isGlobal, type, visibleIn3D)] call BIS_fnc_setTask

Parameters:
:   **taskId**:
      
    [String](String "String") - Task ID
      
    [Array](Array "Array") - In the format of [task ID, parent task ID]
:   **target**: Task owner(s)
      
    [Boolean](Boolean "Boolean") - true to set task of all playable units
      
    [Object](Object "Object") - set task of a specific object
      
    [Group](Group "Group") - set tasks of all objects in the group
      
    [Side](Side "Side") - set tasks of all objects of the given side
      
    [Array](Array "Array") - collection of above types
:   **description**:
      
    [Array](Array "Array") - Task description in the format ["description", "title", "marker"]
      
    [String](String "String") - [CfgTaskDescriptions](Description.ext#CfgTaskDescriptions "Description.ext") class name, if empty string is used then [CfgTaskDescriptions](Description.ext#CfgTaskDescriptions "Description.ext") is searched for a class matching the tasks TaskID
:   **destination** (Optional): Task destination
      
    [Object](Object "Object")
      
    [Array](Array "Array") - either position in format [x,y,z], or [object,precision] as used by setSimpleTaskTarget command
:   **state** (Optional): Task state
      
    [String](String "String") - can be one of following:
      
    "CREATED"
      
    "ASSIGNED"
      
    "AUTOASSIGNED" ("ASSIGNED" when no task is assigned yet, otherwise "CREATED")
      
    "SUCCEEDED"
      
    "FAILED"
      
    "CANCELED"
      
    [Boolean](Boolean "Boolean") - true to set the task as current
:   **priority** (Optional): [Number](Number "Number") - priority. When a current task is completed, system select a next one with the larges priority >= 0
:   **showNotification** (Optional): [Boolean](Boolean "Boolean") - true to show notification (default), false to disable it
:   **isGlobal** (Optional): [Boolean](Boolean "Boolean") - true to set task globally (default), false to set it only locally
:   **type** (Optional): [String](String "String") - task type from CfgTaskTypes, if not defined, type "" is being used
:   **visibleIn3D** (Optional): [Boolean](Boolean "Boolean") - true to make task always visible in 3D (default: false)

Return Value:
:   [String](String "String") - task ID

### Examples

Example 1:
:   ["Task_01", <true>, ["Protect the respawn point.","Respawn Point West","respawn_west"], [MHQ,<false>], "ASSIGNED", 5, <true>, <true>, "Defend", <true>] <call> BIS_fnc_setTask;

### Additional Information

See also:
:   [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setTask&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setTask&oldid=352179>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Tasks](offline_stub "Category:Function Group: Tasks")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")