From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create a task.

Execution:
:   [call](call "call")

Groups:
:   [Tasks](offline_stub "Category:Function Group: Tasks")

### Syntax

Syntax:
:   [owner, taskID, description, destination, state, priority, showNotification, type, visibleIn3D] call BIS_fnc_taskCreate

Parameters:
:   **owner**: Task owner(s)

    * [Boolean](Boolean "Boolean") - true to set task of all playable units
    * [Object](Object "Object") - set task of a specific object
    * [Group](Group "Group") - set tasks of all objects in the group
    * [Side](Side "Side") - set tasks of all objects of the given side
    * [Array](Array "Array") - collection of above types
:   **taskID**:

    * [String](String "String") - Task ID
    * [Array](Array "Array") - In the format of [task ID, parent task ID]
:   **description**:

    * [Array](Array "Array") - Task description in the format ["description", "title", "marker"] - "marker" is depreciated, functionally does nothing
      + Description and Title can also be a [format](format "format") array [ "Text", var1, var2, ... ] where Text will be localized and then formatted per client, see [Example 4](#Example_4)
    * [String](String "String") - [CfgTaskDescriptions](Description.ext#CfgTaskDescriptions "Description.ext") class name, if empty string is used then [CfgTaskDescriptions](Description.ext#CfgTaskDescriptions "Description.ext") is searched for a class matching the tasks TaskID
:   **destination** (Optional): Task destination

    * [Object](Object "Object") - Use [objNull](objNull "objNull") to set no position
    * [Array](Array "Array") - can be one of:
      + format [Position](Position "Position")
      + [target, precision] (as used by [setSimpleTaskTarget](setSimpleTaskTarget "setSimpleTaskTarget"))
        - target: [Object](Object "Object")
        - precision: [Boolean](Boolean "Boolean") - [false](false "false") to use *owner*'s knowledge of *target*, [true](true "true") to force display even if *target* is unknown to *owner*
:   **state**: (Optional, default "CREATED") task state. Can be:

    * [String](String "String") - can be one of following:
      + "CREATED"
      + "ASSIGNED"
      + "AUTOASSIGNED" ("ASSIGNED" when no task is assigned yet, otherwise "CREATED")
      + "SUCCEEDED"
      + "FAILED"
      + "CANCELED"
    * [Boolean](Boolean "Boolean") - [true](true "true") to set the task as current
    * [Number](Number "Number")
      + 0 or less for [false](false "false")
      + > 0 as [true](true "true")
:   **priority**: [Number](Number "Number") - (Optional) priority. When the current task is completed, the system selects the one with the largest priority >= 0. To avoid auto assignment of that task, give it a priority of -1.
:   **showNotification**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) true to show notification, false to disable it
:   **type**: [String](String "String") - (Optional, default "") [vanilla](Arma_3__Task_Framework#Task_Icons "Arma 3: Task Framework") or [custom](Description.ext#CfgTaskTypes "Description.ext") task type; if not defined, empty (no) type is used
:   **visibleIn3D**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true to make task always visible in 3D

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [<civilian>, "task1", ["Do this and you get a cookie", "Earn Cookie", "cookiemarker"], [0,0,0], "ASSIGNED", 2, <true>] <call> BIS_fnc_taskCreate;

Example 2:
:   [<west>, "parentTask", ["This is the parent task.", "Parent task", "cookiemarker2"], <objNull>, 1, 3, <true>] <call> BIS_fnc_taskCreate;
    [<west>, ["subTask", "parentTask"], ["This is the subTask.", "subTask", "cookiemarker2"], <objNull>, 1, 3, <true>] <call> BIS_fnc_taskCreate;

Example 3:
:   in [Description.ext](Description.ext "Description.ext")

    ```
    class CfgTaskTypes
    {
    	class my_CfgTaskType
    	{
    		displayname = "Tank";
    		icon = "Tank_MCO.paa";
    		icon3D = "Tank_MCO.paa";
    	};
    };
    ```

    SQF:

    [<east>, ["taskType_"], ["Setting taskType", "The simple way", "marker2"], <objNull>, 1, 3, <true>, "my_CfgTaskType"] <call> BIS_fnc_taskCreate; // task with a custom icon

Example 4:
:   in [Stringtable.xml](Stringtable.xml "Stringtable.xml")

    ```
    <Key ID="STR_CITY_TASK">
    	<English>Clear %1 of enemies</English>
    	<!-- more languages -->
    </Key>
    ```

    SQF:

    [
    _side,
    _taskID,
    [
    // format array, string to be localised, parameters for format %1, %2 ...
    [ "STR_CITY_TASK", _cityName ],
    [ "STR_CITY_TASK", _cityName ],
    ""
    ]
    ] <call> BIS_fnc_taskCreate;

### Additional Information

See also:
:   [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_taskCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Feb 02, 2018 - 13:15 (UTC)
:   You can define a [CfgTaskDescriptions](Description.ext#CfgTaskDescriptions "Description.ext") part in [description.ext](Description.ext "Description.ext"), such as:

    ```
    class CfgTaskDescriptions
    {
    	class myTask
    	{
    		title = "$STR_MyTaskTitle";
    		description = "$STR_MyTaskDescription";
    	};
    };
    ```

    This should allow tasks to be localised for every player in MP **if created locally**.
    You can use "myTask" as *description* (3rd) parameter.

    ⚠

    For a proper localisation everywhere, see [Hypoxic125](offline_stub "User:Hypoxic125")'s note below.

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Nov 13, 2022 - 04:13 (UTC)
:   Example of Correct Localization Setup Using CfgTaskDescriptions

    ```
    class CfgTaskDescriptions
    {
    	class hyp_infiltrate
    	{
    		title = "STR_HYP_TASKS_INFILTRATE_TITLE";
    		description = "STR_HYP_TASKS_INFILTRATE_DESCRIPTION";
    		// requires stringtable key - NOT localized string
    		// note the lack of "$" before the stringtable key - if "$" is included, languages will be incorrect
    	};
    };
    ```

    // Server Execution
    [<east>, "infiltrate", "hyp_infiltrate", <objNull>, "ASSIGNED", -1, <true>, "MOVE", <false>] <call> BIS_fnc_taskCreate;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_taskCreate&oldid=369829>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Tasks](offline_stub "Category:Function Group: Tasks")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")