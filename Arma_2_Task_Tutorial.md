From Bohemia Interactive Community

(Redirected from [Arma 2:Task Tutorial](index "Arma 2:Task Tutorial"))  

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

## Basics

Tasks were introduced in [Arma 2](offline_stub "Category:Arma 2") and improved in [Arma 3](Arma_3__Task_Framework "Arma 3: Task Framework"). They replaced the [old objective system](Briefing "Briefing.html") used in [Armed Assault](offline_stub "Category:ArmA: Armed Assault") and [Operation Flashpoint](offline_stub "Category:Operation Flashpoint").

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

For **Arma 3**'s Task Tutorial, see [Arma 3: Task Framework Tutorial](Arma_3__Task_Framework_Tutorial "Arma 3: Task Framework Tutorial").

As opposed to the previous system:

* Tasks can be created at any time from anywhere (trigger, script, etc). They do not need to be created in an external file.
* Tasks are created "on the fly" as they are required and not "hidden/shown" anymore.

### States

Task states are in [String](String "String") format.

| Value | Description | Display |
| --- | --- | --- |
| "Assigned" | *grey* - The task is the current one | [Task States](offline_stub "Task States") |
| "Canceled" | *grey diagonal line* - The task has been cancelled |
| "Created" | *black empty* - The task exists, is available but isn't the current one |
| "Failed" | *red crossed* - The task was failed |
| "Succeeded" | *green* - The task was succeeded |
| "None" | *?* |

## Good To Know

Tasks are unit-specific. They are created to a *unit* and not to a *client* (computer).
For example if you create a task for the [player](player "player") unit then [teamSwitch](teamSwitch "teamSwitch") to another unit, this new unit won't have any task.
If you switch back to the original unit, it will have this created task.

⚠

Task creation is **local** and should be executed on every client that needs it, such as every client that *could* access the unit.

The value returned by [createSimpleTask](createSimpleTask "createSimpleTask") is a unique handle to the unit's task, returns a handle (variable which refers to the created task). Each task has a unique handle. Even using same line of code on different client will result in a different handle for the "same" task.

## How to use a task

### Create a task

<private> _myTask [=](a___b) <player> <createSimpleTask> ["taskName1"];

### Set a task's description

<private> _title [=](a___b) "Get the documents";
<private> _description [=](a___b) "Enter the house to find the documents. Hurry, as the enemy is on its way.";
<private> _waypoint [=](a___b) "House";
_myTask <setSimpleTaskDescription> [_description, _title, _waypoint];

### Assign a task

_myTask <setTaskState> "Assigned";
<player> <setCurrentTask> _myTask;

### Set a task's destination

_myTask <setSimpleTaskDestination> <getPosATL> objDocuments; // a position
// or
_myTask <setSimpleTaskTarget> [objDocuments, <true>]; // an object - Arma 2 OA v 1.55

### Set a task's state

_myTask <setTaskState> "Succeeded";

### Delete a task

<player> <removeSimpleTask> _myTask;

## How to read a task's information

### Get a task's state

<taskState> _myTask;

### Get a task's description

<taskDescription> _myTask;

### Get a task's destination

<taskDestination> _myTask;

## See also

* [Arma 3: Task Framework](Arma_3__Task_Framework "Arma 3: Task Framework")
* [Arma 3: Task Framework Tutorial](Arma_3__Task_Framework_Tutorial "Arma 3: Task Framework Tutorial")
* [Tasks Functions](offline_stub "Category:Function Group: Tasks")
* [Briefing Commands](offline_stub "Category:Command Group: Briefing")
* [briefing](briefing "briefing")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Task_Tutorial&oldid=353552>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")