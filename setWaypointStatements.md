From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   The waypoint is done only when the condition is fulfilled. When the waypoint is done, the statement expression is executed.  
    Within the Condition & Statement code string:

    * [this](Magic_Variables#this_2 "Magic Variables") refers to the group leader
    * [thisList](Magic_Variables#thisList "Magic Variables") refers to the group's units

    ⚠

    The **Condition** code is evaluated on the [group owner](groupOwner "groupOwner")'s machine. When condition returns [true](true "true"), for some strange reason, the condition is evaluated one more time. The **OnActivation** code is executed **[globally](Multiplayer_Scripting#Locality "Multiplayer Scripting")**, a.k.a on every client! See [Waypoints](Waypoints "Waypoints").

Groups:
:   [Waypoints](offline_stub "Category:Command Group: Waypoints")

### Syntax

Syntax:
:   waypoint setWaypointStatements [condition, statement]

Parameters:
:   waypoint: [Waypoint](Waypoint "Waypoint")
:   condition: [String](String "String")
:   statement: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _waypoint setWaypointStatements ["true", "hint 'hello'; hint 'goodbye'"];

Example 2:
:   _waypoint setWaypointStatements ["true", "diag_log ['GroupLeader: ', this]; diag_log ['Units: ', thislist]"];

### Additional Information

See also:
:   [waypointStatements](waypointStatements "waypointStatements")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWaypointStatements&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[SilentSpike](offline_stub "User:SilentSpike") - [c](offline_stub "Special:Contributions/SilentSpike")
:   Posted on May 21, 2016 - 16:19 (UTC)
:   Within the completion statement [currentWaypoint](currentWaypoint "currentWaypoint") will give the index of the waypoint being completed (as opposed to the following one).  
      
    This is particularly useful if you need a self deleting waypoint:

    _waypoint setWaypointStatements ["true", "deleteWaypoint [group this, currentWaypoint group this]"]

[RHfront](offline_stub "User:RHfront") - [c](offline_stub "Special:Contributions/RHfront")
:   Posted on May 09, 2017 - 16:35 (UTC)
:   The condition block carries the same rules as functions which return a value.
    The return value must be a [Boolean](Boolean "Boolean").
    One can bypass the use of triggers in this manner:

    _waypoint setWaypointStatements ["code code code; _returnBool", "onActivation block;"];

Retrieved from "<https://community.bistudio.com/wiki?title=setWaypointStatements&oldid=377577>"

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
* [Command Group: Waypoints](offline_stub "Category:Command Group: Waypoints")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")