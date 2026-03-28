From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Return the actual in-mission date and time.

Multiplayer:
:   Returns the current **local** (MP client) in-game date.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Clients' local date is [automatically and periodically synchronised](Multiplayer_Scripting#JIP_Synchronisation "Multiplayer Scripting") with the server date.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   date

Return Value:
:   [Date](Date "Date")

### Examples

Example 1:
:   // in Arma 3
    date <params> ["_year", "_month", "_day", "_hours", "_minutes"];
    // pre Arma 3
    <private> ["_now", "_year", "_month", "_day", "_hours", "_minutes"];
    _now [=](a___b) date; // [2014,10,30,2,30] a.k.a Oct. 30th, 2:30am
    _year [=](a___b) _now <select> 0;
    _month [=](a___b) _now <select> 1;
    _day [=](a___b) _now <select> 2;
    _hours [=](a___b) _now <select> 3;
    _minutes [=](a___b) _now <select> 4;

Example 2:
:   <if> (date <select> 3 [>=](a_greater__b) 19) <then> // 7pm
    {
    <hintSilent> "ah, Arma sunset"; // ...cue bad guys
    };

### Additional Information

See also:
:   [setDate](setDate "setDate") [dateToNumber](dateToNumber "dateToNumber") [numberToDate](numberToDate "numberToDate") [time](time "time") [missionStart](missionStart "missionStart") [systemTime](systemTime "systemTime") [systemTimeUTC](systemTimeUTC "systemTimeUTC")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=date&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jan 23, 2018 - 23:35 (UTC)
:   a useful script to format the date:

    _curDate [=](a___b) date;
    <private> _ddMMyyyy [=](a___b) <format> ["%3/%2/%1",
    _curDate <select> 0,
    (<if> (_curDate <select> 1 [<](a_less_b) 10) <then> { "0" } <else> { "" }) [+](_) <str> (_curDate <select> 1),
    (<if> (_curDate <select> 2 [<](a_less_b) 10) <then> { "0" } <else> { "" }) [+](_) <str> (_curDate <select> 2)
    ];

    it can be shortened to: (no intermediary variable but more request to date)

    <private> _ddMMyyyy [=](a___b) <format> ["%3/%2/%1",
    date <select> 0,
    (<if> (date <select> 1 [<](a_less_b) 10) <then> { "0" } <else> { "" }) [+](_) <str> (date <select> 1),
    (<if> (date <select> 2 [<](a_less_b) 10) <then> { "0" } <else> { "" }) [+](_) <str> (date <select> 2)
    ];

    **EDIT:** or to

    <private> _ddMMyyyy [=](a___b) <format> ["%4%5/%2%3/%1",
    date <select> 0,
    ["", "0"] <select> (date <select> 1 [<](a_less_b) 10),
    date <select> 1,
    ["", "0"] <select> (date <select> 2 [<](a_less_b) 10),
    date <select> 2
    ];

Retrieved from "<https://community.bistudio.com/wiki?title=date&oldid=377601>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")