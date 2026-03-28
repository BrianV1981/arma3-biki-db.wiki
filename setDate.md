From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets mission date and time. Players joining after mission start will get the current server [date](date "date") including the year.

    ⚠

    While the game creates February 29th in a leap year, it removes December 31st.  
    For example, setDate [1980,12,31,12,0] will result in the game jumping to [1981,1,1,12,0] as 1980 is a leap year.

Multiplayer:
:   [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Clients' local date is [automatically and periodically synchronised](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") with the server date.  
    In order to change the date without waiting for automatic synchronisation, use remote execution: [[2001,6,22,12,0]] <remoteExec> ["setDate"];.

Groups:
:   [Mission Information](offline_stub "Category:Command Group: Mission Information")[Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   setDate date

Parameters:
:   date: [Date](Date "Date")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   setDate [1986, 2, 25, 16, 0]; // 4:00pm February 25, 1986

Example 2:
:   // Set the real date:
    <if> (<isServer>) <then>
    {
    <waitUntil> { <time> [>](a_greater_b) 0 };
    [<systemTime> <select> [0, 5]] <remoteExec> ["setDate"];
    };

Example 3:
:   Using setDate with an incorrect (like negative or exceeding) value will still work properly:

    <private> _date [=](a___b) <date>;
    _date <set> [3, 25]; // set hour to 25
    setDate _date; // date = next day 1am

### Additional Information

See also:
:   [date](date "date") [skipTime](skipTime "skipTime") [numberToDate](numberToDate "numberToDate") [dateToNumber](dateToNumber "dateToNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setDate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Alpha](offline_stub "User:Alpha (page does not exist)") - [c](offline_stub "Special:Contributions/Alpha")
:   Posted on Dec 07, 2012 - 11:10 (UTC)
:   This command sets the date for the southern hemisphere only, i.e. when the map is in northern hemisphere a date [2010,12,7,17,0] is in day light and and date [2010,6,7,17,0] is in darkness.

[Osmo](offline_stub "User:Osmo") - [c](offline_stub "Special:Contributions/Osmo")
:   Posted on Oct 31, 2011 - 21:07 (UTC)
:   In multiplayer, the effect of this command is local, not global. The date from the server is synchronized with clients when they join the game (including start of the mission and joining in progress). E.g. if this command is executed on server in the init.sqf before the mission starts, every client will be synchronized with server as mission is started. However, if you run this command in the middle of the mission, effect is local.

[MulleDK13](offline_stub "User:MulleDK13") - [c](offline_stub "Special:Contributions/MulleDK13")
:   Posted on Oct 04, 2014 - 17:43 (UTC)
:   Since an unknown version of Arma 3, this command now has global effect when executed on the server.

[OOKexOo](offline_stub "User:OOKexOo") - [c](offline_stub "Special:Contributions/OOKexOo")
:   Posted on Apr 23, 2017 - 02:58 (UTC)
:   Regarding execution in the middle of a session, the post of [MulleDK13](offline_stub "User:MulleDK13") is not entirely true. If you don't change the year, you are perfectly fine when executing the command on the server only. However, the server does not sync the year. Hence, if you do change the year, you have to execute the command on the server, clients and JIP to account for the missing sync. e.g.

    [[], { setDate [1986, 2, 25, 16, 0] }] <remoteExec> ["call", 0, "JIP_id_setDate"];

Retrieved from "<https://community.bistudio.com/wiki?title=setDate&oldid=377265>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")