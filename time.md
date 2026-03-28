From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns time elapsed since mission started (in seconds). The value is different on each client. If you need unified time, use [serverTime](serverTime "serverTime"). Unlike [uiTime](uiTime "uiTime") the time stops when game is  [paused](isGamePaused "isGamePaused").

Groups:
:   [Time](offline_stub "Category:Command Group: Time")[Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   time

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <private> _future [=](a___b) time [+](_) 30;
    <waitUntil> { time [>=](a_greater__b) _future }; // continue after 30 seconds

Example 2:
:   Wait until mission fully started:

    <waitUntil> { time [>](a_greater_b) 0 };

### Additional Information

See also:
:   [uiTime](uiTime "uiTime") [sleep](sleep "sleep") [date](date "date") [dayTime](dayTime "dayTime") [serverTime](serverTime "serverTime") [skipTime](skipTime "skipTime") [accTime](accTime "accTime") [dateToNumber](dateToNumber "dateToNumber") [timeMultiplier](timeMultiplier "timeMultiplier") [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") [missionStart](missionStart "missionStart") [diag_tickTime](diag_tickTime "diag tickTime") [diag_deltaTime](diag_deltaTime "diag deltaTime") [systemTime](systemTime "systemTime") [systemTimeUTC](systemTimeUTC "systemTimeUTC") [BIS_fnc_timeToString](BIS_fnc_timeToString "BIS fnc timeToString")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=time&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2006-08-04 - 12:02

[hardrock](offline_stub "User:Hardrock")
:   *Notes from before the conversion:*  
    Not to be confused with the **SQS** variable *_time*. Within an **SQS** script, the reserved local variable *_time* returns the time elapsed since the script started running. Note that the value of _time is not saved when the mission is saved and so will be reset to zero when a mission is restarted from a saved position. The value of time is saved correctly and will resume from where it was.

    :   :   *_time* has only special meaning in SQS scripts, in SQF script it is just another variable. --[Killzone_Kid](offline_stub "User:Killzone Kid")

:   Posted on 2007-01-05 - 12:24

[Giova](offline_stub "User:Giova")
:   *Notes from before the conversion:*  
    time works properly in sqf called with execVM command. In an other hand, _time does not works in sqf called with execVM command.(Arma v1.02.5103GER)

:   Posted on 2010-10-02 - 12:02

[teaCup](offline_stub "User:TeaCup")
:   On overloaded servers (below ~10 server FPS), time readings are unreliable. Seconds actually take longer. While the clients keep a steady tempo, server time lags behind, resulting in considerable offset between client and server time (easily 30 minutes for a 2 hour game). Client time is synchronised to server time during JIP, but other than that it runs independently.

:   Posted on 30 Oct 2013

[Dr Eyeball](offline_stub "User:Dr Eyeball")
:   **Arma 3 JIP bug:**  
    As of Arma 3 v1.02, for JIP clients 'time' value will start off counting from 0, not the real 'time' value. After about 2.5sec (on average), it will then jump to a high value and synchronise with the real 'time' value, which could be 900, for example.
    Therefore, do not use 'time' for any start of mission init timeouts; it is unreliable. (It's odd that it doesn't synchronise at the same time as public variables.)

:   Posted on 2016-09-01 - 18:18 (UTC)

[Demellion](offline_stub "User:Demellion")
:   **In MP**: Since per-client time and server time is unconsistant I strongly recommend execution of time-critical tasks from server-side scripts and with [remoteExec](remoteExec "remoteExec") or [remoteExecCall](remoteExecCall "remoteExecCall") (**Since only A3 1.50** alternative may be [publicVariableClient](publicVariableClient "publicVariableClient") with pre-defined handler) as this will eliminate any time calculation lags and make it reliable.

Retrieved from "<https://community.bistudio.com/wiki?title=time&oldid=370500>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Time](offline_stub "Category:Command Group: Time")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")