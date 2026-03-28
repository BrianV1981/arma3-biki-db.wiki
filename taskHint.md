From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Shows info about new, changed or failed task. The text can contain several lines. \n is used to set a line return.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    It is recommended to use [BIS_fnc_showNotification](BIS_fnc_showNotification "BIS fnc showNotification") in order to maintain Arma 3's visual style.

Groups:
:   [Briefing](offline_stub "Category:Command Group: Briefing")

### Syntax

Syntax:
:   taskHint [text, color, icon]

Parameters:
:   text: [String](String "String")
:   color: [Color (RGBA)](Color "Color")
:   icon: [String](String "String") - one of:

    * "taskNew"
    * "taskCurrent"
    * "taskDone"
    * "taskFailed"

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   taskHint ["Task failed.\nBad job!", [1, 0, 0, 1], "taskFailed"];

### Additional Information

See also:
:   [BIS_fnc_showNotification](BIS_fnc_showNotification "BIS fnc showNotification") [Task](Task "Task")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=taskHint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kylania](offline_stub "User:Kylania") - [c](offline_stub "Special:Contributions/Kylania")
:   Posted on Jul 15, 2011 - 03:37 (UTC)
:   Here are the BIS colors:

    taskHint ["New Task!\nHere's your new task!", [1, 1, 1, 1], "taskNew"];
    taskHint ["Task Assigned!\nDo this now!", [1, 1, 1, 1], "taskCurrent"];
    taskHint ["Task Succeeded!\nGood job!", [0.60,0.839215,0.466666,1], "taskDone"];
    taskHint ["Task Failed!\nBad job!", [0.972549,0.121568,0,1], "taskFailed"];
    taskHint ["Task Canceled!\nNever mind!", [0.75,0.75,0.75,1], "taskFailed"];

Retrieved from "<https://community.bistudio.com/wiki?title=taskHint&oldid=377725>"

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