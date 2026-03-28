From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   [Unscheduled](Scheduler "Scheduler") version of [remoteExec](remoteExec "remoteExec"). The only difference between [remoteExec](remoteExec "remoteExec") and remoteExecCall is that remoteExecCall will run **functions** in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler").

    ⚠

    The "Call" in remoteExecCall only means that the remote execution will take place in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") and does **not** mean it will happen right away (see [Example 3](#Example_3)).

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   see [remoteExec](remoteExec "remoteExec")

Parameters:
:   see [remoteExec](remoteExec "remoteExec")

Return Value:
:   see [remoteExec](remoteExec "remoteExec")

### Examples

Example 1:
:   ["hello"] <remoteExec> ["hint"]; // runs unscheduled
    ["hello"] remoteExecCall ["hint"]; // no difference at all

Example 2:
:   ["my message"] <remoteExec> ["BIS_fnc_infoText"]; // correct
    ["my message"] remoteExecCall ["BIS_fnc_infoText"]; // wrong - BIS_fnc_infoText needs a scheduled environment, see its spawn need

Example 3:
:   remoteExecCall ["fnc1"];
    <call> fnc2; // fnc1 may or may not be executed after fnc2
    <call> fnc1;
    <call> fnc2; // fnc2 will be executed after fnc1

### Additional Information

See also:
:   [remoteExec](remoteExec "remoteExec") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") [canSuspend](canSuspend "canSuspend") [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") [remoteExecutedJIPID](remoteExecutedJIPID "remoteExecutedJIPID")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=remoteExecCall&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=remoteExecCall&oldid=369336>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")