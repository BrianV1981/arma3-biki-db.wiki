From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Suspends code execution for given [time](time "time") in seconds. The sleep precision is given by a framerate, the delay given is the minimal delay expected. Must be called inside of a context which is interruptible, i.e. a [script](Script_Handle "Script Handle") executed by [execVM](execVM "execVM") or [spawn](spawn "spawn").

    ⓘ

    * this command will suspend the code for ***at least*** the given amount of time, and can be way more if the [script scheduler](Scheduler "Scheduler") is busy.
    * this command will suspend the script as the game gets paused in single player (and will resume with it). To avoid this, use [uiSleep](uiSleep "uiSleep").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   sleep delay

Parameters:
:   delay: [Number](Number "Number") - in seconds. Negative values will not be considered.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   0 <spawn> {
    sleep 5;
    <hint> "after (at least) 5 seconds...";
    };

Example 2:
:   sleep 5 [+](_) <random> 10; // incorrect - will only sleep for 5 seconds, as it will be interpreted as (sleep 5) (+(random 10))
    sleep (5 [+](_) <random> 10); // correct

### Additional Information

See also:
:   [time](time "time") [uiSleep](uiSleep "uiSleep") [waitUntil](waitUntil "waitUntil") [canSuspend](canSuspend "canSuspend") [execVM](execVM "execVM") [spawn](spawn "spawn") [sleep vs uiSleep](sleep_vs_uiSleep "sleep vs uiSleep") [Control Structures](Control_Structures "Control Structures")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=sleep&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[CrashDome](offline_stub "User:CrashDome") - [c](offline_stub "Special:Contributions/CrashDome")
:   Posted on Dec 20, 2006 - 20:53 (UTC)
:   Sleep suspends both SQF functions and SQF scripts. In functions, the calling script is still in suspension due to waiting for a return from the [call](call "call") command. The game engine will continue, however. See [Function](Function "Function") for more detail.

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Feb 12, 2007 - 20:16 (UTC)
:   Sleep durations between .0005 and .02 will cause the same delay (roughly .02 seconds).  
    Delays of .0005 and less have **no** effect (i.e, the sleep call will return immediately).

[Sbsmac](offline_stub "User:Sbsmac") - [c](offline_stub "Special:Contributions/Sbsmac")
:   Posted on Feb 13, 2007 - 22:32 (UTC)
:   The comment above is a little misleading. The game engine appears to work by processing frames and then checking to see whether scripts are available to execute.
    Sleep causes the script/function to be suspended until at least the specified time has elapsed.
    To wait for the next frame, or give other scripts a chance to run, use Sleep 0.001.

[Inkompetent](offline_stub "User:Inkompetent") - [c](offline_stub "Special:Contributions/Inkompetent")
:   Posted on Jun 16, 2007 - 00:13 (UTC)
:   For scripts called by the [Init Event Handler](Arma_3__Event_Handlers#Init "Arma 3: Event Handlers") the first sleep command will suspend the script at the briefing screen at the start of a mission. The script will continue after the briefing screen, when actually "in game".

Retrieved from "<https://community.bistudio.com/wiki?title=sleep&oldid=370495>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")