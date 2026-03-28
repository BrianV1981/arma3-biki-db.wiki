From Bohemia Interactive Community

(Redirected from [BIS fnc MP (Take On Helicopters)](index "BIS fnc MP (Take On Helicopters)"))

![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   Send function for remote execution (and executes locally if conditions are met).

Execution:
:   [call](call "call")

Groups:
:   [Multiplayer](offline_stub "Category:Function Group: Multiplayer")

### Syntax

Syntax:
:   [params, functionName, target, isSpawn, isPersistent] call BIS_fnc_MP

Parameters:
:   **params**: [Anything](Anything "Anything") - function params
:   **functionName**: [String](String "String") - function name
:   **target**: [Object](Object "Object") - (Optional, default everyone) function will be executed only where unit is local
:   **isSpawn**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true for calling function using 'spawn' command (otherwise 'call' is used)
:   **isPersistent**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true for persistent call (will be called now and for every JIP client)

Return Value:
:   [Array](Array "Array") - sent packet

### Examples

Example 1:
:   Log a message for every connected player:

    ["Imma spamming your log!", "BIS_fnc_log"] <call> BIS_fnc_MP;

Example 2:
:   Send a message containing "Hello World" to every player, including the ones who joins later using JIP:

    [["Hello World"], "BIS_fnc_guiMessage", <nil>, <true>, <true>] <call> BIS_fnc_MP;

### Additional Information

See also:
:   [remoteExec](remoteExec "remoteExec") [remoteExecCall](remoteExecCall "remoteExecCall") [BIS_fnc_MPexec](BIS_fnc_MPexec "BIS fnc MPexec")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_MP&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Send function for remote execution (and executes locally if conditions are met).

    ⚠

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") This function has been replaced by [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall"). While BIS_fnc_MP still works (to provide backwards compatibility), it is now deprecated and should no longer be used. See [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") for more information.

Execution:
:   [call](call "call")

Groups:
:   [Multiplayer](offline_stub "Category:Function Group: Multiplayer")

### Syntax

Syntax:
:   [params, functionName, target, isPersistent, isCall] call BIS_fnc_MP

Parameters:
:   **params**: [Anything](Anything "Anything") - function arguments. Variables can be local.
:   **functionName**: [String](String "String") - [function](offline_stub "Category:Functions") or [scripting command](offline_stub "Category:Scripting Commands") name.
:   **target**:

    * [Object](Object "Object") - the function will be executed only where unit is local [default: everyone]
    * [String](String "String") - the function will be executed only where object or group defined by the variable with passed name is local
    * [Boolean](Boolean "Boolean") - [true](true "true") to execute on each machine (including the one where the function was called from), false to execute it on server only
    * [Number](Number "Number") - function will be executed only on client with the given [owner](owner "owner") ID
    * [Side](Side "Side") - function will be executed only on clients where the player is on the specified side
    * [Group](Group "Group") - function will be executed only on clients where the player is in the specified group
    * [Array](Array "Array") - array of targets of types listed above
:   **isPersistent**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true for persistent call (will be called now and for every JIP client)
:   **isCall**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true if function should be [called](call "call") on target machine, false to [spawn](spawn "spawn") it

Return Value:
:   [Array](Array "Array") - sent packet

### Examples

Example 1:
:   // logs a message for every player on the server.
    ["Imma spamming your log!", "BIS_fnc_log"] <call> BIS_fnc_MP;

Example 2:
:   // send a hint containing "Hello World" to every player, including the ones who joins later using JIP.
    ["Hello World", "hint", <true>, <true>] <call> BIS_fnc_MP;

Example 3:
:   // executes "playerConnected.sqf" script on server every time a player joins the game.
    [[[], "playerConnected.sqf"], "BIS_fnc_execVM", <false>, <true>] <call> BIS_fnc_MP;

Example 4:
:   // adds action to every player including JIP. "..." = further optional arguments (see addAction)
    [[<player>], ["My Action Title", "myAction.sqf" /* etc */]], "addAction", <true>, <true>] <call> BIS_fnc_MP;

### Additional Information

See also:
:   [BIS_fnc_MPexec](BIS_fnc_MPexec "BIS fnc MPexec") [Remote Execution](Arma_3_Remote_Execution "Arma 3 Remote Execution")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_MP&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Fireball](offline_stub "User:Fireball") - [c](offline_stub "Special:Contributions/Fireball")
:   Posted on Apr 02, 2013 - 19:02 (UTC)
:   Note that the function you provide as argument is *not* transferred to the remote client or server.
    You will have to use either

    1. functions defined in global namespace
    2. functions defined depending on where you want to execute them; in server or/and client code if you separate it using conditions on [isServer](isServer "isServer") or [local](local "local") [player](player "player")
    3. pre-defined BIS functions

    You can also execute scripts remotely like this:

    ["myScript.sqf", "BIS_fnc_execVM", <true>, <true>] <call> BIS_fnc_MP;

    Or transfer code as parameter (not recommended) like that:

    [{ <hint> "Hello World!"; }, "BIS_fnc_spawn", <true>, <true>] <call> BIS_fnc_MP;

[kylania](offline_stub "User:Kylania") - [c](offline_stub "Special:Contributions/kylania")
:   Posted on Jul 04, 2013 - 21:20 (UTC)
:   «

    « One key note when designing a mission/script is to limit the amount of use you make of the isPersistent parameter. It is not recommended to use it often for vehicle creation, object creation, etc.  
    Each time you use the isPersistent parameter it adds to a BIS Logic which is used to sync all clients and new clients that join, excessive use of the command will make the logic build up and eventually you will cause the server to desync out because of the massive amount of data it has to send to all clients and JIP clients to try to keep them in sync.  
      
    It is highly recommended to make as little use as possible of the isPersistent option unless you have to for network performance sake. » – [Tonic](http://forums.bistudio.com/member.php?75622-Tonic-_)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 10, 2013 - 13:37 (UTC)
:   If you need to achieve a single global execution of an existing function on all PCs including your own, the syntax could not be any more simple than: [arguments, functionname] [call](call "call") BIS_fnc_MP; This is particularly useful with commands such as [switchMove](switchMove "switchMove") where the command effect is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").
    For example to make sure animation is played on every PC, first define a global function on every PC (maybe inside init.sqf):

    switchMoveEverywhere [=](a___b) <compileFinal> "
    _this select 0 switchMove (_this select 1);
    ";

    Then execute BIS_fnc_MP on only one PC which will in return execute *switchMoveEverywhere* function everywhere:

    [
    [
    <player>,
    "AmovPercMstpSrasWrflDnon_AadjPpneMstpSrasWrflDleft"
    ],
    "switchMoveEverywhere"
    ] <call> BIS_fnc_MP;

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on May 23, 2015 - 21:47 (UTC)
:   Adding onto what Killzone_Kid said, a custom function isn't necessary when using only a single command.

    [
    [<player>, "AmovPercMstpSrasWrflDnon_AadjPpneMstpSrasWrflDleft"],
    "switchMove"
    ] <call> BIS_fnc_MP;

[Warka](offline_stub "User:Warka") - [c](offline_stub "Special:Contributions/Warka")
:   Posted on Jun 08, 2015 - 12:08 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

    From version 1.50 the function BIS_fnc_MP will use the engine based remote execution.

    * This will positively affect its performance, namely processing speed and amount of transferred data.
    * The syntax and functionality of BIS_fnc_MP will remain same to retain the backward compatibility.
    * To prevent abusing of the [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") commands the BIS_fnc_MP will use, the content authors will be able to define the operation modes as well as white-lists for commands/functions for clients and server separately.
    * White-lists defined in *[CfgRemoteExecCommands](CfgRemoteExecCommands "CfgRemoteExecCommands")* and *[CfgRemoteExecFunctions](CfgRemoteExecFunctions "CfgRemoteExecFunctions")* won't be supported from 1.48 as they will be replaced by the new structure more powerful and detailed structure: [CfgRemoteExec](CfgRemoteExec "CfgRemoteExec").

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Jul 20, 2015 - 21:07 (UTC)
:   Pay close attention to where and when you call BIS_fnc_MP. If you use it on the server during init, it will probably run before the player is loaded into the server, and the player behaves more like a JIP. Either waiting for the briefing to end ([time](time "time") > 0), or using the JIP parameter in BIS_fnc_MP are two ways of getting around this issue.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_MP&oldid=330764>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: Multiplayer](offline_stub "Category:Function Group: Multiplayer")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")