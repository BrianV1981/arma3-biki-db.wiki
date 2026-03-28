From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.05") [1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Executes the given [server command](Multiplayer_Server_Commands "Multiplayer Server Commands"). Requires you to be **logged-in** [admin](admin "admin") as client to execute on a client, or provide the **serverCommandPassword** with the serverCommand execution as client/server to basically also get logged in [admin](admin "admin") permissions.

    ⓘ

    * Available commands for execution can be found with [serverCommandAvailable](serverCommandAvailable "serverCommandAvailable")
    * Commands that can be executed can be found with [serverCommandExecutable](serverCommandExecutable "serverCommandExecutable")

    ⚠

    If serverCommand is executed on a client, it must be executed from [UI context](isUIContext "isUIContext"), such as ["onButtonDown"](User_Interface_Event_Handlers#onButtonDown "User Interface Event Handlers") or similar events (see [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers")).

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   serverCommand command

Parameters:
:   command: [String](String "String")

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if a non valid command is used ("#blah"), false otherwise (was always [true](true "true") before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.40") [1.40](offline_stub "Category:Introduced with Arma 3 version 1.40"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.40") [1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

### Alternative Syntax

Syntax:
:   password serverCommand command

Parameters:
:   password: [String](String "String") - case-sensitive password defined in [server config](Arma_3__Server_Config_File "Arma 3: Server Config File") with serverCommandPassword param
:   command: [String](String "String") - server command

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if command failed at some stage. [true](true "true") doesn't mean that command succeeded.

### Examples

Example 1:
:   serverCommand "#logout";

Example 2:
:   Create button on the main map which will show userlist to anyone who clicks on it:

    <with> <uiNamespace> <do>
    {
    <private> _ctrl [=](a___b) <findDisplay> 12 <ctrlCreate> ["RscButton", -1];
    _ctrl <ctrlSetPosition> [0,0,0.5,0.1];
    _ctrl <ctrlSetText> "USERLIST";
    _ctrl <ctrlCommit> 0;
    _ctrl <ctrlAddEventHandler> ["ButtonDown",
    {
    serverCommand "#userlist";
    }];
    };

Example 3:
:   serverCommand <format> ["#kick %1",_name];

Example 4:
:   <private> _passwordWasOK [=](a___b) "MyServerCommandPassword" serverCommand "#lock";

### Additional Information

See also:
:   [serverCommandAvailable](serverCommandAvailable "serverCommandAvailable") [serverCommandExecutable](serverCommandExecutable "serverCommandExecutable") [admin](admin "admin") [isUIContext](isUIContext "isUIContext")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=serverCommand&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=serverCommand&oldid=377886>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.05](offline_stub "Category:Introduced with Arma 2 version 1.05")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")
* [Introduced with Arma 3 version 1.40](offline_stub "Category:Introduced with Arma 3 version 1.40")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")