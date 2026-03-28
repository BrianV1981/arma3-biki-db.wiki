From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   Asks the server to execute the given function or script command on the given target machine(s).

    * Functions are executed in the [scheduled environment](Scheduler#Scheduled_Environment "Scheduler"); suspension is allowed.
    * Script commands are executed in the [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler"); suspension is not allowed (see [Example 7](#Example_7)).

    Read [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") for more information about remote execution, security features and JIP techniques.

    ⓘ

    remoteExec/[remoteExecCall](remoteExecCall "remoteExecCall") can be used in single player as well, as it is considered as player-hosted multiplayer.

    ⚠

    The direct execution of [call](call "call") or [spawn](spawn "spawn") via remoteExec (or [remoteExecCall](remoteExecCall "remoteExecCall")) should be avoided to prevent issues in cases where the remote execution of [call](call "call") or [spawn](spawn "spawn") is blocked by [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec"). It is instead recommended to create a function to be itself remote-executed.

    ⚠

    The order of persistent remote execution for JIP players is not guaranteed, i.e. the order in which multiple calls are added is not necessarily the order they will be executed for joining player.

Multiplayer:
:   Remote executions are queued and are therefore executed in the same order on remote clients (see [Example 8](#Example_8)).

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   params remoteExec [order, targets, JIP]

Parameters:
:   **params**: [Anything](Anything "Anything") **but** [Structured Text](Structured_Text "Structured Text") - *order*'s parameter

    ⚠

    [Structured Text](Structured_Text "Structured Text") is **not** meant to be sent over network.
:   **order**: [String](String "String") - function or command name; while any function or command can be used here, only those allowed by [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec") will actually be executed
:   **targets** - (Optional, default 0):

    * [Number](Number "Number") (See also [Machine network ID](Multiplayer_Scripting#Machine_network_ID "Multiplayer Scripting")):
      + **0:** the order will be executed globally, i.e. on the server and every connected client, including the machine where remoteExec originated
      + **2:** the order will only be executed on the server - is both dedicated and hosted server. See [for more info](Multiplayer_Scripting#Different_machines_and_how_to_target_them "Multiplayer Scripting")
      + **Other number:** the order will be executed on the machine where [clientOwner](clientOwner "clientOwner") matches the given number
      + **Negative number:** the effect is inverted: **-2** means every client but not the server, **-12** means the server and every client, except for the client where [clientOwner](clientOwner "clientOwner") returns 12
    * [Object](Object "Object") - the order will be executed where the given object is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting")
    * [String](String "String") - interpreted as an [Identifier](Identifier "Identifier") (variable name); the function / command will be executed where the object or group identified by the variable with the provided name is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting")
    * [Side](Side "Side") - the order will be executed on machines where the player is on the specified side
    * [Group](Group "Group") - the order will be executed on machines **where the player is in the specified group** (**not** where said group is local!)
    * [Array](Array "Array") - array of any combination of the types listed above
:   **JIP** - (Optional, default [false](false "false")):

    * [Boolean](Boolean "Boolean") - if [true](true "true"), a unique JIP ID is generated and the remoteExec statement is added to the JIP queue from which it will be executed for every JIP
    * [String](String "String"):
      + if the string is empty, it is interpreted as [false](false "false")
      + if the string is in format "[Number](Number "Number"):[Number](Number "Number")" (e.g. "0:0"), it is interpreted as a [netId](netId "netId") (see below)
      + else the string is treated as a custom JIP ID and the remoteExec statement is added to the JIP queue, replacing statements that have the same JIP ID
    * [Object](Object "Object"), [Group](Group "Group") or [netId](netId "netId") - the persistent execution of the remoteExec statement is attached to the given object or group, replacing any previous statement that has the same JIP ID.  
      When the object / group is deleted, the remoteExec statement is automatically removed from the JIP queue

    The **JIP** parameter can only be used if the **targets** parameter is 0 or a negative number.  
    See also [Example 3](#Example_3) on how to remove statements from the JIP queue.

Return Value:
:   * [nil](nil "nil") - In case of error.
    * [String](String "String") - In case of success (see [remoteExecutedJIPID](remoteExecutedJIPID "remoteExecutedJIPID")).
      + If the **JIP** parameter was [false](false "false") or an empty string, the return value is "".
      + If the **JIP** parameter was [true](true "true") or a custom JIP ID, the JIP ID is returned.
      + If the **JIP** parameter was an [Object](Object "Object"), a [Group](Group "Group") or a [netId](netId "netId"), the (corresponding) [netId](netId "netId") is returned.

### Alternative Syntax

Syntax:
:   remoteExec [functionName, targets, JIP]

Parameters:
:   **functionName**: [String](String "String") - see the main syntax above for more details.
:   **targets**: [Number](Number "Number"), [Object](Object "Object"), [String](String "String"), [Side](Side "Side"), [Group](Group "Group") or [Array](Array "Array") - (Optional, default 0) see the main syntax above for more details.
:   **JIP**: [Boolean](Boolean "Boolean"), [String](String "String"), [Object](Object "Object"), [Group](Group "Group") or [netId](netId "netId") - (Optional, default [false](false "false")) see the main syntax above for more details.

Return Value:
:   [nil](nil "nil") or [String](String "String") - see the main syntax above for more details.

### Examples

Example 1:
:   How to write remoteExec/[remoteExecCall](remoteExecCall "remoteExecCall") with arguments - note the colours:
    `hint "Hello";
    // becomes
    ["Hello"] remoteExec ["hint"];
    "Hello" remoteExec ["hint"]; // alternatively`
    `unit1 setFace "Miller";
    // becomes
    [unit1, "Miller"] remoteExec ["setFace"];`
    `cutRsc ["", "BLACK OUT"];
    // becomes
    [["", "BLACK OUT"]] remoteExec ["cutRsc"]; // double brackets are needed as the unary command takes an array`
    `// functions, however, do not need double squared brackets
    ["line 1", "line 2"] spawn BIS_fnc_infoText;
    // becomes
    ["line 1", "line 2"] remoteExec ["BIS_fnc_infoText"];`

Example 2:
:   send an order to specific machines:

    "message" remoteExec ["hint"]; // sends a hint message to everyone
    "message" remoteExec ["hint", 0]; // sends a hint message to everyone, identical to "message" remoteExec ["hint"]
    "message" remoteExec ["hint", -2]; // sends a hint message to everybody but the server (also not hosted server)
    "message" remoteExec ["hint", myCar]; // sends a hint message where myCar is local
    "message" remoteExec ["hint", <-><clientOwner>]; // sends a hint message to everybody but the current machine

Example 3:
:   Add statements to the JIP queue:

    <private> _jipId [=](a___b) ["mission state: the car is broken"] remoteExec ["systemChat", 0, <true>]; // adds the hint to the JIP queue and returns the JIP queue order id
    <waitUntil> { <canMove> _car };
    remoteExec ["", _jipId]; // the systemChat order is removed from the JIP queue

    ["mission state: the car is broken"] remoteExec ["systemChat", 0, _queueObject];
    // ...
    remoteExec ["", _queueObject]; // the order attached to _queueObject is removed

    <private> _jipId [=](a___b) ["mission state: the car is broken"] remoteExec ["systemChat", 0, "MY_JIP_ID"]; // _jipId is actually "MY_JIP_ID" now
    <waitUntil> { <canMove> _car };
    ["mission state: the car is repaired"] remoteExec ["systemChat", 0, "MY_JIP_ID"]; // this order replaces the previous one
    // ...
    remoteExec ["", "MY_JIP_ID"]; // the "MY_JIP_ID" order is removed from the JIP queue

Example 4:
:   Some more complex examples:

    ["Open", <true>] remoteExec ["BIS_fnc_arsenal", MyTargetPlayer];
    [MyCurator, [[MyObject1, MyObject2], <false>]] remoteExec ["addCuratorEditableObjects", 2];

Example 5:
:   A tricky example: executing <player> <setAmmo> [<primaryWeapon> <player>, 1]; (on machines where the player is in MyGroup):

    [<player>, [<primaryWeapon> <player>, 1]] remoteExec ["setAmmo", MyGroup]; // WRONG: the local player object is used here!
    [{ <player> <setAmmo> [<primaryWeapon> <player>, 1]; }] remoteExec ["call", MyGroup]; // CORRECT: the remote player object is used here

Example 6:
:   **[Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") "performance trick"**  
    This [0, -2] <select> <isDedicated> check is worth it to avoid **function** server-side calculations only. See also [Example 9](#Example_9) for an advanced solution.

    ["message"] remoteExec ["BIS_fnc_infoText"]; // not ideal - the function will still run on the dedicated server for nothing
    ["message"] remoteExec ["BIS_fnc_infoText", [0, -2] <select> <isDedicated>]; // ideal - the dedicated server will not run the code, a player-hosted server will
    ["message"] remoteExec ["hint", [0, -2] <select> <isDedicated>]; // the check is too expensive to be worthy - it becomes worthy if the server logs an RPT warning
    ["message"] remoteExec ["hint"]; // the (dedicated) server will automatically ditch hint usage due to it not having an interface
    <private> _allPlayersTarget [=](a___b) [0, -2] <select> <isDedicated>; // caching the result for multiple usages makes it worthy - think of [headless clients](Arma_3__Headless_Client "Arma 3: Headless Client") as well
    ["message 1"] remoteExec ["hint", _allPlayersTarget];
    ["message 2"] remoteExec ["hint", _allPlayersTarget];

    ⓘ

    See [Example 9](#Example_9) below for an advanced example.

Example 7:
:   As said in the description: **commands** will be executed in an [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler")

    [{ <sleep> 1 }] remoteExec ["call"]; // will throw an error: it is forbidden to use sleep (or waitUntil, etc) in unscheduled environment

Example 8:
:   "Message 1" remoteExec ["systemChat"];
    "Message 2" remoteExec ["systemChat"];
    // will result in
    // "Message 1"
    // "Message 2"
    // in this exact order on clients

Example 9:
:   It is possible to create a "to all players" remote exec target variable:

    <if> (<isServer>) <then>
    {
    TO_ALL_PLAYERS [=](a___b) [0, -2] <select> <isDedicated>;
    <publicVariable> "TO_ALL_PLAYERS";
    };

    Show HC-compatible version

    If [Headless Clients](Arma_3__Headless_Client "Arma 3: Headless Client") are involved:

    <if> (<isServer>) <then>
    {
    TO_ALL_PLAYERS [=](a___b) [0, -2] <select> <isDedicated>;
    <private> _allNegativeHCs [=](a___b) <allPlayers> <apply> { <getPlayerID> [_x](Magic_Variables#x) } <select> { [_x](Magic_Variables#x) [!=](a____b) "-1" } // all valid playerIDs
    <apply> { <getUserInfo> [_x](Magic_Variables#x) } <select> { [_x](Magic_Variables#x) <select> 7 } // filter by HC
    <apply> { <->([_x](Magic_Variables#x) <select> 1) }; // get negative network ID
    <if> (_allNegativeHCs <isNotEqualTo> []) <then>
    {
    TO_ALL_PLAYERS [=](a___b) [TO_ALL_PLAYERS] [+](_) _allNegativeHCs;
    };
    <publicVariable> "TO_ALL_PLAYERS";
    <addMissionEventHandler> ["OnUserConnected", {
    <params> ["_networkId"];
    <private> _userInfo [=](a___b) <getUserInfo> _networkId;
    <if> [!](__a)(_userInfo <select> 7) <exitWith> {}; // not a HC
    <if> (TO_ALL_PLAYERS <isEqualType> 0) <then> // number to array conversion
    {
    <if> (TO_ALL_PLAYERS [==](a____b) 0) <then> // player-hosted
    {
    TO_ALL_PLAYERS [=](a___b) [<->(_userInfo <select> 1)];
    }
    <else> // -2, dedicated server
    {
    TO_ALL_PLAYERS [=](a___b) [TO_ALL_PLAYERS, <->(_userInfo <select> 1)];
    };
    }
    <else> // already an array
    {
    TO_ALL_PLAYERS <pushBackUnique> <->(_userInfo <select> 1);
    };
    <publicVariable> "TO_ALL_PLAYERS";
    }];
    };

    [↑ Back to spoiler's top](#bikisp69c215f23c914)

    // client or server will always target the good machines
    ["Yay!"] remoteExec ["hint", TO_ALL_PLAYERS];

### Additional Information

See also:
:   [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") [remoteExecCall](remoteExecCall "remoteExecCall") [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner") [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") [canSuspend](canSuspend "canSuspend") [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") [remoteExecutedJIPID](remoteExecutedJIPID "remoteExecutedJIPID")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=remoteExec&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Dec 29, 2015 - 20:28 (UTC)
:   remoteExec and [remoteExecCall](remoteExecCall "remoteExecCall") are currently filtered by BattlEye's remoteexec.txt, the string analyzed by BE is formatted the same way as the following example's output:

    <format> ["%1 %2", functionName, <str> <params>]

    If [CfgRemoteExec](CfgRemoteExec "CfgRemoteExec") class Functions is set to mode = 1;, the following remoteexec.txt exclusion can be used to safely allow all whitelisted *_fnc_* functions taking an array as parameter to go through:

    [!=](a____b)"\w+?_fnc_\w+? \[[\S\s]*\]"

    Any attempt to exploit this exclusion using other RE methods like [createUnit](createUnit "createUnit") will run into "Error Missing ;" without any malicious code being executed. Mod makers should refrain from remote-executing raw commands from clients, as they require individual exclusions, and instead use *_fnc_* functions taking an array as parameter, which are covered by the above exclusion.

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Jan 30, 2017 - 18:35 (UTC)
:   [someArgs] remoteExec ['someCommand', 2, <true>];

    will fail, as you can't use JIP and remoteExec on server only

    [someArgs] remoteExec ['someCommand', 2]; // works

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Mar 05, 2021 - 00:48 (UTC)
:   The remoteExec'ed function only has to exist on the target machine. For example:

    // initPlayerLocal.sqf
    TAG_fnc_testRemote [=](a___b) {
    <hint> "Remote Exec Received";
    };

    // executed on a DEDICATED server
    remoteExec ["TAG_fnc_testRemote", -2];

    Will display a hint for every client. This is especially useful for when the server is running a mod that is not required by clients.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Sep 19, 2024 - 08:33 (UTC)
:   It is not possible to use two negative owners to exclude two clients, you'll end up REing all clients:

    args remoteExec ["func", [-2, -3]]; // Doesn't work, gonna execute on every client

Retrieved from "<https://community.bistudio.com/wiki?title=remoteExec&oldid=370655>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")