From Bohemia Interactive Community

(Redirected from [Locality in Multiplayer](index "Locality in Multiplayer"))  

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

This page aims to explain notions and specificities of Multiplayer Scripting and its differences with Singleplayer Scripting.  
It features three parts:

1. [Notions and general knowledge](#Notions_and_general_knowledge)
2. [Structuring Multiplayer code](#Structuring_Multiplayer_code)
3. [Testing locally](#Testing_locally)

# Notions and general knowledge

## The basics

[![](/wikidata/images/thumb/1/16/network_client-server.png/300px-network_client-server.png)](offline_stub)

Client-Server relationship

* In Multiplayer, players are connected to a **server**.
  + The server is a machine that distributes information among clients, such as unit positions, vehicle speeds, etc.
  + The server can be either a dedicated machine, or hosted by a player; in the latter it means the server can have a [player](player "player") unit.
* A machine connected to a server is called a **client**.
  + Clients can join a mission *after* it started: they are considered "[JIP](#Join_In_Progress)" and scripting should be adapted to them. See the [Join In Progress](#Join_In_Progress) chapter for more information.

ⓘ

In Singleplayer, the game acts as a player-hosted server ([isServer](isServer "isServer") returns true).

⚠

Some Multiplayer commands do **not** work in Singleplayer, such as [netId](netId "netId")!  
The other way around, some Singleplayer commands do not work in Multiplayer (e.g [setAccTime](setAccTime "setAccTime")).

## Locality

### Definitions

* **LOCAL** is an attribute for the machine where the command/script/function is executed or the AI calculated.
  + to check if an argument is local, use the [local](local "local") command
* **REMOTE** means **non local** - on another machine. All player-controlled soldiers are remote units to a dedicated server, for example.
  + to check if an argument is remote, simply use <not> <local> _myObject
* [commands](offline_stub "Category:Scripting Commands") arguments and effects can be either **local** or **global**:

|  |  |
| --- | --- |
| [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | a **local** argument means an argument that is processed on the machine where the command is executed |
| [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | a **global** argument means any argument, even a remote one |
| [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | a **local** effect means that the effect will only happen on the machine where the command is executed |
| [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | a **global** effect means that all the computers will receive it |
| [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting") | **server exec** means that the command or function has to be executed on the server machine, either mission host or dedicated server |

ⓘ

See also:

* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")
* [Functions: Global Effect](offline_stub "Category:Functions: Global Effect")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

### Different machines and how to target them

ⓘ

* For obvious reasons, a server cannot be [JIP](#Join_In_Progress).
* Use [didJIP](didJIP "didJIP") to determine if a client joined during the game.

| [Scripting Commands](offline_stub "Category:Scripting Commands") | Server | | Player client | [Headless client](Arma_3__Headless_Client "Arma 3: Headless Client") | Note |
| --- | --- | --- | --- | --- | --- |
| Dedicated | Player-Hosted |
| <isDedicated> | Checked | Unchecked | Unchecked | Unchecked | Dedicated server |
| <hasInterface> [&&](a____b) <isServer> | Unchecked | Checked | Unchecked | Unchecked | Player server |
| <hasInterface> [&&](a____b) <not> <isServer> | Unchecked | Unchecked | Checked | Unchecked | Player client |
| <not> <hasInterface> [&&](a____b) <not> <isDedicated> | Unchecked | Unchecked | Unchecked | Checked | Headless client |
| <isServer> | Checked | Checked | Unchecked | Unchecked | Any server |
| <hasInterface> | Unchecked | Checked | Checked | Unchecked | Any player |
| Miscellaneous | | | | | |
| <not> <isServer> | Unchecked | Unchecked | Checked | Checked | All server clients, including headless clients, but excluding player host |
| <not> <isDedicated> | Unchecked | Checked | Checked | Checked | Everything but a dedicated server |
| <not> <hasInterface> | Checked | Unchecked | Unchecked | Checked | Headless clients and dedicated server |

**For an extended version for all games, click** Show text

ⓘ

Before [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") [1.99](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") and the backport of [isServer](isServer "isServer"), the server could be identified by placing a [Game Logic](Game_Logic "Game Logic") in the editor (that would always remain local to the server), then using the following: <local> myLogic.

| Targeted machine | Operation Flashpoint | Armed Assault | Arma 2 | Arma 3 |
| --- | --- | --- | --- | --- |
| **Dedicated Server** A server without a human player behind it | <isServer> [&&](a____b) <isNull> <player> | <isServer> [&&](a____b) <isNull> <player> | <isDedicated> | <isDedicated> |
| **Player Server** A server hosted by a player | <isServer> [&&](a____b) <not> <isNull> <player> | <isServer> [&&](a____b) <not> <isNull> <player> | <isServer> [&&](a____b) <not> <isDedicated> | <hasInterface> [&&](a____b) <isServer> |
| **Server** Any server, dedicated or hosted | <isServer> | <isServer> | <isServer> | <isServer> |
| **Player Client** A player connected since the lobby | <not> <isServer> [&&](a____b) <not> <isNull> <player> | <not> <isServer> [&&](a____b) <not> <isNull> <player> | <not> <isServer> [&&](a____b) <not> <isNull> <player> | <hasInterface> [&&](a____b) <not> <isServer> |
| **JIP Player Client** A player connected in the middle of a mission | N/A | <not> <isServer> [&&](a____b) <isNull> <player> | <not> <isServer> [&&](a____b) <isNull> <player> | <hasInterface> [&&](a____b) <didJIP> |
| **Headless Client** A client without a human player behind it (used to offload server calculations) | N/A | | | <not> <hasInterface> [&&](a____b) <not> <isServer> |
| **JIP Headless Client** Headless client connected during the ongoing mission | N/A | | | <not> <hasInterface> [&&](a____b) <not> <isServer> [&&](a____b) <didJIP> |

[↑ Back to spoiler's top](#bikisp69c1ab86e741e)

* If you want to know if the current machine is a server (Dedicated Server or Player Server), use [isServer](isServer "isServer").
* If you want to know if the current machine has a player (Player Server included), use [hasInterface](hasInterface "hasInterface").

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

Since Arma 3, a server-only init file is available: **initServer.sqf** (see [Event Scripts](Event_Scripts "Event Scripts"))

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**[BIS_fnc_getNetMode](BIS_fnc_getNetMode "BIS fnc getNetMode")** can be used to have a string value representing the local machine status ("DedicatedServer", "Server", "HeadlessClient", "Client", "SinglePlayer" ).  
This function doesn't make the JIP distinction and should be used along [didJIP](didJIP "didJIP").

### General information about locality

* about [player](player "player"):
  + a [player](player "player")'s unit is **always** local to the (human) player's machine
  + a dedicated server doesn't have a [player](player "player") unit (<isNull> <player> returns [true](true "true"))
  + to know if a certain unit is *a* player, use [isPlayer](isPlayer "isPlayer")
* groups and AI:
  + an AI group with a player-leader will be local to the player's computer
  + a subordinate player being in a player-lead group will remain local to its computer (see bulletpoint #1)
* objects:
  + a driven vehicle is always local to the machine of its driver (not the commander's, not the gunner's)
  + terrain objects (buildings, vegetation, roads etc.) are local everywhere (<local> <nearestBuilding> <player> returns [true](true "true") on every client)
  + editor-placed objects and empty vehicles are local to the server
  + editor-placed **triggers** are created on every machine unless specified otherwise ("Server Only" [Eden Editor](offline_stub "Category:Eden Editor") option ticked)
  + units created with [createUnit](createUnit "createUnit") will be local to the computer that issued the command
  + objects and vehicles created with [createVehicle](createVehicle "createVehicle") will be local to the computer that issued the command

### Locality changes

* if the player-leader dies, the AI is transferred to the machine where the new leader is local (server in case of AI, client in case of another player)
* [joining](join "join") AI units will change locality to the new leader's computer
* locality will change from server to client when a player gets in an empty vehicle
* locality can also change in the event of a [Team Switch](Team_Switch "Team Switch") or usage of [selectPlayer](selectPlayer "selectPlayer")

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

Since Arma 3 the ["Local" Event Handler](Arma_3__Event_Handlers#Local "Arma 3: Event Handlers") triggers when an object's locality is changed.

### Code examples

| Code | Argu-ments | Effect | Description |
| --- | --- | --- | --- |
| remoteUnit <setDamage> 1; | [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | Any unit (local or remote) will die, and all the computers will know |
| localUnit <addMagazine> "30Rnd_556x45_STANAG"; | [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | Only a local unit can have its inventory edited with this command, but all the machines will be notified: if a player looks into the *localUnit* inventory, the added magazine will be there |
| remoteUnit <setFace> "Miller"; | [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | Any unit (local or remote) can get its face changed, but the new face will not be propagated through the network. Only the local machine's player will see the effect of the command ⓘ  This command should ideally be **executed on every machine**, for example with:   [remoteUnit, "Miller"] <remoteExec> ["setFace", 0, <true>];   See the [Remote Execution](#Remote_Execution) chapter for more information. |
| localCamera <cameraEffect> ["Internal", "Back"]; | [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") | Only a local camera can be entered, and of course only the local machine will see through this camera |

## Network ID

Network IDs identify machines and network objects. They can be used to target proper machines with remote execution; see the [Remote Execution](#Remote_Execution) chapter for more information.

⚠

**A machine ID** ([ownerID](owner "owner")) is not to be confused with **an object's network ID** ([netId](netId "netId")).

### Machine network ID

Every machine, including the server, has a **network ID**.  
A server always has an ID of **2**, every new client has the next number (the first client will be number **3**, second client number **4**, etc.)

* To get the current machine's ID, use [clientOwner](clientOwner "clientOwner").
* To get the machine ID of an object's owner, use [owner](owner "owner") *object* (MP only).
* To get the machine ID of a group's owner, use [groupOwner](groupOwner "groupOwner") *object* (MP only).

ⓘ

**0** and **1** are special values:

* **0** means **everyone** (including the server)
* **1** means **current machine** but **is not implemented** and should **not** be used.

### Object network ID

Every object synchronised through the network has a network ID, shortened to **netId**.

* To get an object's netId, use [netId](netId "netId") (MP only). **SP & MP variant:** [BIS_fnc_netId](BIS_fnc_netId "BIS fnc netId")
* To get an object from a netId, use [objectFromNetId](objectFromNetId "objectFromNetId") (MP only). **SP & MP variant:** [BIS_fnc_objectFromNetId](BIS_fnc_objectFromNetId "BIS fnc objectFromNetId")
* To get a group from a netId, use [groupFromNetId](groupFromNetId "groupFromNetId") (MP only). **SP & MP variant:** [BIS_fnc_groupFromNetId](BIS_fnc_groupFromNetId "BIS fnc groupFromNetId")

## Sending information across network

### Remote Execution

Since Arma 3 v1.50, [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") efficient engine network commands are available:

"Message to everyone, including JIP players!" <remoteExec> ["hint", 0, <true>];

See [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution") for more information.

Arma 3 alpha introduced [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") (**obsolete** since Arma 3 v1.50, use the above version):

["Message to everyone, including JIP players!", "hint", <true>, <true>] <call> <BIS_fnc_MP>; // obsolete since Arma 3 v1.50, use remoteExec or remoteExecCall

Arma 2 introduced the [Arma 2: Multiplayer Framework](Arma_2__Multiplayer_Framework "Arma 2: Multiplayer Framework") (not present in Arma 3):

// having the Functions module placed in the editor
<waitUntil> { <not> <isNil> "BIS_MPF_InitDone"; };
[<nil>, <nil>, rHINT, "Message to everyone!"] <call> [RE](Arma_2__Multiplayer_Framework);

### PublicVariable commands

PublicVariable commands allow to send **global** variables to specified machines.

* Network reception is guaranteed
* Short variable names should be used for network performance
* These commands shouldn't be used intensely for the same reason

| Command | Effect | [JIP](#Join_In_Progress) synchronised |
| --- | --- | --- |
| [publicVariable](publicVariable "publicVariable") | Set/update a variable value from the local machine to all the other machines (including server) | Checked |
| [publicVariableServer](publicVariableServer "publicVariableServer") | Set/update a variable value **from a client to the server** | Unchecked |
| [publicVariableClient](publicVariableClient "publicVariableClient") | Set/update a variable value **from the local machine** (not necessarily the server) **to a specific client** | Unchecked |

#### How it works

The server has the variable ABC_Score to broadcast:

ABC_Score [=](a___b) 5; // sets the value
<publicVariable> "ABC_Score" // publishes the variable (do not forget the quotes!)

This sends the variable name and value to the clients.

* If the variable is not yet declared on their machine, it will declare it as well.
* If the variable already exists, **the value is overridden** by the server's value.
* If the variable changes again on the server, it has to be manually [publicVariable](publicVariable "publicVariable")'d once again!
* A [JIP](#Join_In_Progress) player will synchronise **server's** [publicVariable](publicVariable "publicVariable")'d variables **before** executing **init.sqf**. See [Initialisation Order](Initialisation_Order "Initialisation Order") for more information.
  + A JIP player will **not** synchronise [publicVariableClient](publicVariableClient "publicVariableClient")-received variables after he disconnects/reconnects. Only server-known public variables sent with [publicVariable](publicVariable "publicVariable") will be synchronised.

### setVariable command

Available since Arma 2, the **public** version of the [setVariable](setVariable "setVariable") command (alternative syntax) allows you to store a variable into an object and spread this variable across the network.

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

In Arma 3 it is possible to broadcast the [nil](nil "nil") value, thus deleting the variable from the target.

## Player connection events

The following commands will execute given code when a player is connecting or disconnecting. This code will run for players connecting in the lobby **and** for [JIP](#Join_In_Progress) players!

* ["PlayerConnected" mission Event Handler](Arma_3__Mission_Event_Handlers#PlayerConnected "Arma 3: Mission Event Handlers")
* ["PlayerDisconnected" mission Event Handler](Arma_3__Mission_Event_Handlers#PlayerDisconnected "Arma 3: Mission Event Handlers")

ⓘ

Before Arma 3 v1.58, use [BIS_fnc_addStackedEventHandler](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler") for [onPlayerConnected](onPlayerConnected "onPlayerConnected")/[onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected").

## Client state

A client state is the client's connection state. It can be obtained with [getClientState](getClientState "getClientState") and [getClientStateNumber](getClientStateNumber "getClientStateNumber") commands on both server and clients.

| [getClientStateNumber](getClientStateNumber "getClientStateNumber") | [getClientState](getClientState "getClientState") | Description |
| --- | --- | --- |
| 0 | "NONE" | No client (or singleplayer) |
| 1 | "CREATED" | Client is created |
| 2 | "CONNECTED" | Client is connected to server, message formats are registered |
| 3 | "LOGGED IN" | Identity is created |
| 4 | "MISSION SELECTED" | Mission is selected |
| 5 | "MISSION ASKED" | Server was asked to send / not send mission |
| 6 | "ROLE ASSIGNED" | Role was assigned (and confirmed) |
| 7 | "MISSION RECEIVED" | Mission received |
| 8 | "GAME LOADED" | Island loaded, vehicles received |
| 9 | "BRIEFING SHOWN" | Briefing was displayed |
| 10 | "BRIEFING READ" | Ready to play mission |
| 11 | "GAME FINISHED" | Game was finished |
| 12 | "DEBRIEFING READ" | Debriefing read, ready to continue with next mission |

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

## Join In Progress

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")

**Join In Progress** (JIP) is the ability for a player to connect while a game is running, unlike in Operation Flashpoint where one had to wait for the game to be over.  
It was introduced in [Operation Flashpoint: Elite](offline_stub "Category:Operation Flashpoint: Elite") on Xbox and [Armed Assault](offline_stub "Category:ArmA: Armed Assault") on PC.

A player that joined in progress will be referred to as **JIP player**.

ⓘ

To disable JIP on a server:

* the server admin can disable playable slots on the role selection screen
* the mission designer can [disable AI](Description.ext#disabledAI "Description.ext") within mission config

However, JIP remains available if respawn is enabled in the mission.

### JIP Synchronisation

A JIP player will have a lot of information synchronised ([publicVariable](publicVariable "publicVariable")'d and [setVariable](setVariable "setVariable") server variables for example) by the game **before** accessing the mission itself; see below:

| Information | Arma 1 | Arma 2 | Arma 3 |
| --- | --- | --- | --- |
| date/time | Checked | Checked | Checked |
| date/time + [setDate](setDate "setDate")/[skipTime](skipTime "skipTime") | Unchecked | Unchecked | Checked |
| weather ([overcast](overcast "overcast"), [fog](fog "fog")) | Unchecked | Checked | Checked |
| weather + [setOvercast](setOvercast "setOvercast")/[setFog](setFog "setFog")/[setRain](setRain "setRain")/[setLightnings](setLightnings "setLightnings") | Unchecked | Unchecked | Checked |
| time passed since mission start ([time](time "time") command) | Unknown | Unknown | Checked |
| [publicVariable](publicVariable "publicVariable")-sent variables ([Number](Number "Number"), [String](String "String"), [Structured Text](Structured_Text "Structured Text"), [Array](Array "Array"), [Code](Code "Code")) | Checked | Checked | Checked |
| [publicVariable](publicVariable "publicVariable")-sent variables ([nil](nil "nil")) | Unchecked | Unchecked | Checked |
| [setVariable](setVariable "setVariable")-assigned variables (when alternative syntax's *public* parameter is set to true) | N/A | Checked | Checked |
| [remoteExec](remoteExec "remoteExec")- and [remoteExecCall](remoteExecCall "remoteExecCall")-executed code if *JIP* prerequisites are met | N/A | | Checked |

⚠

All the **initialisation fields** code get executed again for **each and every JIP connecting player**.  
This means that code with global effect [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") (such as [setDamage](setDamage "setDamage")) **WILL** be re-executed (depending on locality)!

### Related Commands

* [remoteExec](remoteExec "remoteExec")
* [remoteExecCall](remoteExecCall "remoteExecCall")
* [didJIP](didJIP "didJIP")
* [didJIPOwner](didJIPOwner "didJIPOwner")
* [exportJIPMessages](exportJIPMessages "exportJIPMessages")
* [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP")

## See also

* [Headless Client](Arma_3__Headless_Client "Arma 3: Headless Client")
* [Initialisation Order](Initialisation_Order "Initialisation Order")
* [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution")

# Structuring Multiplayer code

## Responsibilities

* The **server** initialises and works with **variables**
* A connecting or connected **player-client** gets the mission data from the server
* Once an objective is reached, **the server tells the players** via [remoteExec](remoteExec "remoteExec")/[remoteExecCall](remoteExecCall "remoteExecCall"), [publicVariable](publicVariable "publicVariable") or [setVariable](setVariable "setVariable")
* Players can get their client-side UI code triggered by the server

See [this earlier chapter](#Different_machines_and_how_to_target_them) to know how to target specific machines.

### Server

The **Server** must be considered as the one ruler of the mission. He is the game's referee and all the decisions should come from it. All the values on the server should be considered as **true**.  
Consider the server as a powerful machine where you can put all the mission conditions and heavy scripting on.
In case of a very heavy mission, the server can be assisted by [Headless Clients](Arma_3__Headless_Client "Arma 3: Headless Client") (this involves a per-mission specific design).

Server-side code must gather or wait all the variables (potentially from client-side scripts and [publicVariableServer](publicVariableServer "publicVariableServer")) and take and broadcast its decisions accordingly using [publicVariable](publicVariable "publicVariable").

Server-side code should ideally **not** make any reference to a [player](player "player") variable considering a server can potentially be **dedicated**, unless you want to force this mission to be player-hosted (such as Arma 2's campaign).

ⓘ

Use [allPlayers](allPlayers "allPlayers"), [BIS_fnc_listPlayers](BIS_fnc_listPlayers "BIS fnc listPlayers"), [playableUnits](playableUnits "playableUnits") (and [switchableUnits](switchableUnits "switchableUnits") for SP compatibility) to refer to players.

### Client

The **Client** must be considered as an average machine that can leave the game at any moment.
**No mission-vital code must be executed on its side** and **no decisions must be taken client-side**.  
Again, **one must expect that any client can disconnect at any moment**.

The client executes all the (local) UI code ([Post Process Effects](Post_Process_Effects "Post Process Effects"), [Dialogs](Arma__GUI_Configuration "Arma: GUI Configuration"), etc.)  
The player's machine should not deal with a great piece of code.

⚠

Do not forget that a server **can** be a player, and therefore should execute player code in that case.

The proper way to check for player-side condition is

<if> (<hasInterface>) <then> { /* (...) */ };

Note that the following example is **incorrect**:

<if> (<isServer>) <then>
{
// ...
}
<else> // WRONG: a server CAN be a player
{
// ...
};

## Code writing

The usual four steps of coding are the following:

* Think it well
  + If you cannot figure out how to write your code, say what you want to do out loud or write it down in your language, then replace it by code little by little.
* Make it work
  + use the [-showScriptErrors](Arma_3__Startup_Parameters#Developer_Options "Arma 3: Startup Parameters") startup parameter to see your code errors.
* Make it readable
  + name your variables properly, as if you had to give it to someone that should get it without the need of explaining
* Optimise then
  + use more performance-friendly commands, reduce your search radius and loop frequencies once everything works.

See [Code Optimisation - Rules](Code_Optimisation#Rules "Code Optimisation") for advices and more information.

## See also

* [Event Scripts](Event_Scripts "Event Scripts")
* [Code Optimisation](Code_Optimisation "Code Optimisation")

# Local Multiplayer Testing

To ensure all cases, your mission should ideally work properly:

* in Singleplayer
* in Player-hosted Multiplayer
* in a Dedicated Server-hosted game

The following chapters explain how to mimic multiple clients on one computer. Of course, nothing prevents you from inviting friends to play your mission and report bugs!

## Dedicated Server

To properly test MP scripting locality issues, it is recommended to run a **dedicated server** and connect with **two** clients. In order to do so:

* In your server executable's [server.cfg](Arma_3__Server_Config_File "Arma 3: Server Config File"):

  ```
  loopback = true;	// force LAN-only server
  kickDuplicate = 0;	// disable duplicate Arma kick

  // needed in case of Headless Client test only
  headlessClients[]	= { "127.0.0.1" };
  localClient[]		= { "127.0.0.1" };
  ```
* Run the game twice from Steam and connect each (with -showScriptErrors flag)
  + If you use one screen for the first client and the other screen for the second client, use -noPause -window launcher options. This will not pause render if the window doesn't have focus.

    ⚠

    Be sure to disable [BattlEye](BattlEye "BattlEye") or it will close any additional instances.
* Try your mission and check for script errors:
  + on client's screens and [RPT files](arma.RPT "arma.RPT")
  + in your server's [RPT files](arma.RPT "arma.RPT")

| Pros | Cons |
| --- | --- |
| * Tests almost all "can go wrong" scenarios * Can test [Headless Clients](Arma_3__Headless_Client "Arma 3: Headless Client"), persistent server, server restart, admin login/logout | * Misses cases where [isDedicated](isDedicated "isDedicated") is used instead of [isServer](isServer "isServer") * "Big" setup |

## Player-Hosted Server

While this method covers less cases than the [Dedicated Server Test](#Dedicated_Server_Test) method above, this method is faster:

* Open the [Arma 3: Launcher](Arma_3__Launcher "Arma 3: Launcher") and disable [BattlEye](BattlEye "BattlEye")
* Select the mods that the host will use (if any)
* Launch the game using the Play/Play with Mods button
* Select the mods that clients will use
* Launch the game again using the Play/Play with Mods button
* In the first game instance (server), host the mission either through local hosting or with [Eden Editor](offline_stub "Category:Eden Editor") MP mission type launch
* In the second game instance (client), join the session using the MP tab LAN section and entering the mission hosted by the server

| Pros | Cons |
| --- | --- |
| * Fast setup (with quick modlist support) * Helps find cases where [isDedicated](isDedicated "isDedicated") is used instead of [isServer](isServer "isServer") | * May miss locality issues (code that happens to run on the server because it runs on the server's *client* like e.g [hideObjectGlobal](hideObjectGlobal "hideObjectGlobal")) * No headless client testing (this can be solved by using a custom [server.cfg](Arma_3__Server_Config_File "Arma 3: Server Config File")) |

## See Also

* [Arma 3: Dedicated Server](Arma_3__Dedicated_Server "Arma 3: Dedicated Server")
* [server config](Arma_3__Server_Config_File "Arma 3: Server Config File")

Retrieved from "<https://community.bistudio.com/wiki?title=Multiplayer_Scripting&oldid=376938#Locality>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")