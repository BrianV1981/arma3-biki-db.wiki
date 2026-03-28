From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Attach a statement to a unit. The statement is propagated over the network in MP games, it can be executed by invoking [processInitCommands](processInitCommands "processInitCommands").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    For security reasons, the command was disabled in Arma 3. Use [remoteExec](remoteExec "remoteExec") for remote execution.

Multiplayer:
:   The statement will be sent to clients connecting after the command has been executed.  
    Note that the statement will be executed automatically by [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") clients before [init.sqs](Event_Scripts#init.sqs "Event Scripts")/[init.sqf](Event_Scripts#init.sqf "Event Scripts") have been executed - see [Initialisation Order](Initialisation_Order "Initialisation Order").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   unitName setVehicleInit statement

Parameters:
:   unitName: [Object](Object "Object")
:   statement: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier3 setVehicleInit "this allowFleeing 0";

### Additional Information

See also:
:   [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") [Initialisation Order](Initialisation_Order "Initialisation Order") [processInitCommands](processInitCommands "processInitCommands") [clearVehicleInit](clearVehicleInit "clearVehicleInit")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVehicleInit&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   03:12, 20 March 2008 (CET)

[Crowe](offline_stub "User:Crowe")
:   setVehicleInit statements will be executed in the order of the unit creation time.
    This means, the statements of units who have been placed in the editor first, will be executed first.

:   Posted on 2016-05-22 - 21:38 (UTC)

[AgentRev](offline_stub "User:AgentRev")
:   [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") will accept an object as JIP parameter, which make them behave in a very similar way to setVehicleInit before it was disabled.

Retrieved from "<https://community.bistudio.com/wiki?title=setVehicleInit&oldid=364116>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")