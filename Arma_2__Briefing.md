From Bohemia Interactive Community

Category: [Briefing](offline_stub "Category:Briefing")

The briefing is an essential part of any mission. It usually displays a synopsis of what to do to complete the mission, as well as objectives.

Prior to Arma 2, briefings were constructed through a [Briefing.html](Briefing "Briefing.html") file.

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

For Arma 3 briefing, see [Arma 3: Briefing](Arma_3__Briefing "Arma 3: Briefing").

## Briefings

### Adding Notes

Example:

<player> <createDiaryRecord> ["Diary", ["Situation", "Things are looking bad."]];

This adds a note called 'Situation', and when you click on that a bigger message screen comes up with the message 'Things are looking bad.'

### Adding Tasks

See [Tasks](Tasks "Tasks").
Example:

tskExample1 [=](a___b) <player> <createSimpleTask> ["Task Message"];
tskExample1 <setSimpleTaskDescription> ["Task Message", "Task Title", "Task HUD Title"];
// Make sure you have an empty marker called 'mkrObj1'
// and you will see a semi-transparant circular marker which will light up when you set the task as active.
tskExample1 <setSimpleTaskDestination> (<getMarkerPos> "mkrObj1");

In your diary, "Task Title" is displayed for each task you set, and when you click on each task, it is "Task Message" appears. And "Task HUD Title" is what gets shown on the HUD.

We force a task upon a player by executing this on his machine:

<player> <setCurrentTask> tskExample1; // This will highlight the objective marker, and show him the through the HUD where the objective is.

We alter the task status during the mission by the following options:

tskExample1 <setTaskState> "SUCCEEDED"; // Makes the checkbox green
tskExample1 <setTaskState> "FAILED"; // Puts a red cross in the checkbox
tskExample1 <setTaskState> "CANCELED"; // Puts a grey diagonal line through the checkbox
tskExample1 <setTaskState> "CREATED"; // Clears the checkbox (makes it look like you've just created it)

You can show the state of the task with the [taskHint](taskHint "taskHint") command, or for an alternative method see this [OFPEC topic](http://www.ofpec.com/forum/index.php?topic=33768.0).

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Briefing&oldid=339780>"

[Category](offline_stub "Special:Categories"):

* [Briefing](offline_stub "Category:Briefing")