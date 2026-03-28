From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.05") [1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns [true](true "true") if given [serverCommand](serverCommand "serverCommand") is available on current machine, [false](false "false") if not.

    ⓘ

    Execution via [RCon](BattlEye#RCon "BattlEye") is basically being **logged-in** as [admin](admin "admin") in terms of permissions.

    | Arma 3 [Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands") | Available to | | | |
    | --- | --- | --- | --- | --- |
    | Client | Voted [Admin](admin "admin") | Logged [Admin](admin "admin") | [Server Host](isServer "isServer") |
    | #login, #userlist, #beclient, #vote | Checked | Checked | Checked | Checked |
    | #kick, #debug | Unchecked | Checked | Checked | Checked |
    | #lock, #unlock, #maxping, #maxdesync, #maxpacketloss | Unchecked | Unchecked | Checked | Checked |
    | #logout, #restart, #mission, #missions, #reassign, #monitor, #init | Unchecked | Checked | Checked | Unchecked |
    | #shutdown, #restartserver, #restartserveraftermission, #shutdownaftermission, #dctimeout, #exec, #monitords, #beserver | Unchecked | Unchecked | Checked | Unchecked |
    | #logentities, #exportjipqueue | Unchecked | Unchecked | Checked | Checked |
    | Profiling type builds only: #captureframe, #captureslowframe | Unchecked | Unchecked | Checked | Checked |

    To check if a [server command](Multiplayer_Server_Commands "Multiplayer Server Commands") can be executed in the current environment, use [serverCommandExecutable](serverCommandExecutable "serverCommandExecutable").

    ⓘ

    The table above does not apply to the command's password variant on a dedicated server as everything is available to it.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   serverCommandAvailable command

Parameters:
:   command: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _can [=](a___b) serverCommandAvailable "#kick";

Example 2:
:   <if> (serverCommandAvailable "#logout") <then>
    {
    <hint> "You are a some sort of admin";
    };

### Additional Information

See also:
:   [serverCommand](serverCommand "serverCommand") [serverCommandExecutable](serverCommandExecutable "serverCommandExecutable") [admin](admin "admin") [isServer](isServer "isServer") [Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=serverCommandAvailable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=serverCommandAvailable&oldid=370060>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")