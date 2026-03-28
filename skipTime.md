From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Jumps the specified number of hours forward or backward.  
    The time of day and tides are adjusted, but no changes are made to any units. If present, the lower level of clouds instantly jump to the position they would be in if time had passed normally.

Multiplayer:
:   In Arma 3 (around v1.14) skipTime executed on the server will get synced in 5 seconds or so with all the clients. It will also be [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") compatible. skipTime executed on a client will change time on client for about 5 seconds after which it will sync back to server time.  
    For other games' behaviour, see [Multiplayer Scripting - Join In Progress](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting").

    ⚠

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") skipTime is limited to max +/- 1000 hours per skip for game stability. The command is intended for short time jumps. For large intervals, use [setDate](setDate "setDate").

Groups:
:   [Time](offline_stub "Category:Command Group: Time")[Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   skipTime duration

Parameters:
:   duration: [Number](Number "Number") - hours to skip. A positive value will create a forward time jump, a negative value will jump backwards.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   skipTime 5;

Example 2:
:   skipTime (5[/](a___b)60); // be sure to use parentheses, otherwise here (skipTime 5)/60 will happen

Example 3:
:   <while> {<true>} <do>
    {
    skipTime 0.00333;
    <sleep> 0.1; // smooth time transition
    };

Example 4:
:   skipTime ((_timeToSkipTo <-> <dayTime> [+](_) 24) [%](a___b) 24); // skip forward to a specific time, irrespective of the current mission time

### Additional Information

See also:
:   [setDate](setDate "setDate") [accTime](accTime "accTime") [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") [timeMultiplier](timeMultiplier "timeMultiplier") [BIS_fnc_setDate](BIS_fnc_setDate "BIS fnc setDate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=skipTime&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Apr 17, 2007 - 04:01 (UTC)
:   In ArmA & OFP, skipTime does not actually estimate weather changes beyond moving the clouds across the sky.
    Weather counters continue as if no time has passed.
    The [setDate](setDate "setDate") command can be used instead of skiptime to change the time *without* the visual give-away of the lower clouds jumping.

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Nov 02, 2011 - 22:06 (UTC)
:   I cannot confirm this for OA 1.60 beta (85889):
    MP: Even though the immediate effect of skipTime is only local,
    the new time will propagate through the network after 30 seconds or so.
    Instead the [date](date "date"), which includes time, is synced automatically for new JIP clients - NOT for present instances.
    So one has to apply skipTime on all instances in MP (server + all present clients).

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 25, 2013 - 02:45 (UTC)
:   This command is blocking and in some cases it may take up to 1.5 seconds (probably depends on CPU) for it to calculate the changes to the environment, during which the game will microfreeze. It largely depends on weather changes, which are quite random. However one thing remains consistent, skipTime 24 hours is always almost instant. This is quite helpful when used in conjunction with commands such as [setOvercast](setOvercast "setOvercast") for instant and seamless effect. To try it yourself use this script:

    0 <spawn> {
    <for> "_i" <from> 1 <to> 24 <do> {
    [_time](Magic_Variables#time) [=](a___b) <diag_tickTime>;
    skipTime _i;
    <diag_log> [_i, <diag_tickTime> <-> [_time](Magic_Variables#time)];
    <sleep> 3;
    };
    };

    One of the results (results will vary depending on weather conditions):  
    Show results

    ```
    [1,1.44507]
    [2,1.46118]
    [3,1.33105]
    [4,1.396]
    [5,0.0310059]
    [6,1.37891]
    [7,1.4502]
    [8,1.37817]
    [9,1.37695]
    [10,1.37012]
    [11,1.448]
    [12,1.32593]
    [13,1.45508]
    [14,1.448]
    [15,0.0349121]
    [16,0.0368652]
    [17,1.25903]
    [18,1.38599]
    [19,1.4519]
    [20,0.052002]
    [21,0.0400391]
    [22,0.0490723]
    [23,1.35205]
    [24,0.0151367] // this is always the lowest
    ```

Retrieved from "<https://community.bistudio.com/wiki?title=skipTime&oldid=369075>"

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
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")