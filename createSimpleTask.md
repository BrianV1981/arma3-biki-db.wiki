From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a new [Task](Task "Task") and adds it to the Diary.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Using the **[Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")** instead is recommended

    ⓘ

    When task is added as a child, it appears as subcategory to the parent task in the Tasks menu and can be parent to another child task. However this is cosmetic appearance as each task has own id and can be referenced directly via diary link.

Multiplayer:
:   The task effect is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"), it will only exist on the client it was added.

Groups:
:   [Briefing](offline_stub "Category:Command Group: Briefing")

### Syntax

Syntax:
:   unit createSimpleTask [name, parentTask]

Parameters:
:   unit: [Object](Object "Object") - unit to add this new task
:   name: [String](String "String")
:   parentTask: [Task](Task "Task") - (Optional, [taskNull](taskNull "taskNull")) - The new task will be a sub task of the parent task

Return Value:
:   [Task](Task "Task") - the new task

### Examples

Example 1:
:   _currentTask [=](a___b) <player> createSimpleTask ["NewTask"];

Example 2:
:   _childTask [=](a___b) <player> createSimpleTask ["ChildTask", _currentTask];

### Additional Information

See also:
:   [simpleTasks](simpleTasks "simpleTasks") [removeSimpleTask](removeSimpleTask "removeSimpleTask") [setSimpleTaskDescription](setSimpleTaskDescription "setSimpleTaskDescription") [setSimpleTaskDestination](setSimpleTaskDestination "setSimpleTaskDestination") [setTaskState](setTaskState "setTaskState") [setTaskResult](setTaskResult "setTaskResult") [taskState](taskState "taskState") [Tasks](Tasks "Tasks") [Briefing](Briefing "Briefing")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createSimpleTask&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jul 02, 2011 - 11:45 (UTC)
:   * Creating child will position the new task just under the parent task.
    * Creating another "normal" (parent) task will create a new line **above** the others. Think of it if you want ordered objectives.
    * Succeeding parent task will automatically succeed childs, whatever their [taskState](taskState "taskState") was set to. (I.E. If a task is set as a child to another, it will be completed when its parent is complete.. no matter if the child task really was or not).
    * This command has to be executed again for it to be applied for JIP players - no server sync

    Full step by step code from beginning to end:  
    **Step 1: create a new simpleTask**

    MySimpleTask [=](a___b) <player> createSimpleTask [(<localize> "STR_aSimpleTask")];

    You may create a task at any given point in time. You just need to be aware of the fact, that you've created the task for a single unit (the player). So if you make use of teamSwitch, respawn or similiar, you need to think about how to manage this, so all of these units will have up to date tasks assigned to them.
    Second, it is a good practice to use a stringtable, even if you do not plan (yet) to offer translations.  
    **Step 2: task destination**  

    MySimpleTask <setSimpleTaskDestination> _destination;

    variable/pointer-to-your-task setSimpleTaskDestination some-position. That's it.  
    **Step 3: task description**

    MySimpleTask <setSimpleTaskDescription> [
    <localize> "STR_aSimpleTaskLongText",
    <localize> "STR_aSimpleTask",
    <localize> "STR_aSimpleTaskWaypointLabel"
    ];

    Again, no magic involved here. You take your task, the command setSimpleTaskDescription an pass an array with three strings in it.
    The first string is the long description text, the second is the name/title of the task and the last one will show up on-screen on the waypoint in cadet mode.  
    **Step 4: set and update task states**

    MySimpleTask <setTaskState> "CREATED";

    And that's it. Here a minimal working example:

    MySimpleTask [=](a___b) <player> createSimpleTask ["simple task title"];
    MySimpleTask <setSimpleTaskDestination> (<position> <player>);
    MySimpleTask <setSimpleTaskDescription> [
    "simple task long description",
    "simple task title",
    "simple task waypoint label"
    ];
    MySimpleTask <setTaskState> "CREATED";

    And then later in the mission:

    MySimpleTask <setTaskState> "SUCCEEDED";

    If you want to keep the player in the loop about the status of tasks, you may always do this:

    [<objNull>, <objNull>, MySimpleTask, "SUCCEEDED"] <execVM> "CA\Modules\MP\data\scriptCommands\taskHint.sqf";

Retrieved from "<https://community.bistudio.com/wiki?title=createSimpleTask&oldid=353044>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Briefing](offline_stub "Category:Command Group: Briefing")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")