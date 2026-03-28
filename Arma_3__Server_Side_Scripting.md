From Bohemia Interactive Community

Category: [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")

The server has a separate Virtual Machine (VM) running administration scripts. This VM is completely independent on the game scripting environment and is designed to automate some administration tasks related to player administration and cheat detection. The basic way how scripts are executed is via event handlers reacting to some typical events, server admin can also execute individual commands using a chat command #exec.

Event handlers are defined in the [server.cfg](Arma_3__Server_Config_File "Arma 3: Server Config File") file.

## Event Handlers

| Event Name | Description | Handler Parameters |
| --- | --- | --- |
| doubleIdDetected | 2nd user with the same ID detected | user id |
| onUserConnected | user has connected | user id |
| onUserDisconnected | user has disconnected | user id |
| onHackedData | modification of signed pbo detected | user id, file name |
| onDifferentData | signed pbo detected with a valid signature, but a different version than a server has (very strict test, use sparingly, no longer supported in Arma 2 OA 95232) | user id, file name |
| onUnsignedData | unsigned data detected | user id, file name |
| onUserKicked | if a user is kicked | user id, kick type ID, reason |
| regularCheck | called time by time for each user, test index is growing, example: `0 checkFile _this` | user id, test index |
| onPlayerJoinAttempt [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") | Called repeatedly while a new player is trying to join the server. Must return either "ACCEPT", "DELAY" or "REFUSE":  * "ACCEPT": the player is let through into the server. * "DELAY": the player stays in the loading screen and is not let into the server. * "REFUSE": the player is kicked; a kick message can be appended by sending "REFUSE_You were kicked because reason". | * userId: [String](String "String") - the DirectPlay ID of the connecting player, see [getPlayerID](getPlayerID "getPlayerID") * waitTime: [Scalar](Scalar "Scalar") - the time in second since when the players connection attempt has started. How long the player has been waiting in loading screen. |
| sendChatMessage[Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") | Send a "System" chat message to the specified user | * userId: [String](String "String") - the DirectPlay ID of the connecting player, see [getPlayerID](getPlayerID "getPlayerID") * message: [String](String "String") - Text message to be sent (If message starts with $, it will be sent as localized chat message and displayed in the receivers language) |

## Commands

### Specific Commands

| Command Syntax | Category | Description |
| --- | --- | --- |
| users | User | List users, each user is described as an array in format [id, name] |
| kick userId reason | User | Kick off given user id from the server, with an optional text |
| ban userId reason | User | Add given user id into the ban list, with an optional text |
| unkick userId | User | Remove a kick from the server's list |
| unban userId | User | Remove a ban from the server's list |
| clearKicks | User | Clear all existing kicks from the server's list |
| clearBans | User | Clear all existing bans from the server's list |
| numberOfFiles userId | File | number of addons files used for given player - can be used to determine suitable values for checkFile |
| level checkFile [userId, fileIndex] | File | See [Addon Signature](ArmA__Armed_Assault__Addon_Signatures "ArmA: Armed Assault: Addon Signatures") for a file with given index on given user computer, level determines test depth (0 = default, 1 = deep. Note: deep can be very slow) |
| level checkExe userId | File | Start the integrity check of game executable for given user. Level defines how exhaustive the test should be |
| lock | Game | Lock/unlock the session |

### Shared Commands

* [!](__a "! a")
* [+](_ "+")
* [-](- "-")
* [:](a___b "a : b")
* [abs](abs "abs")
* [acos](acos "acos")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [allUsers](allUsers "allUsers")
* [append](append "append")
* [apply](apply "apply")
* [arrayIntersect](arrayIntersect "arrayIntersect")
* [asin](asin "asin")
* [assert](assert "assert")
* [atan](atan "atan")
* [atg](atg "atg")
* [breakOut](breakOut "breakOut")
* [call](call "call")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [callExtension](callExtension "callExtension")
* [case](case "case")
* [ceil](ceil "ceil")
* [comment](comment "comment")
* [compile](compile "compile")
* [compileFinal](compileFinal "compileFinal")
* [cos](cos "cos")
* [count](count "count")
* [deg](deg "deg")
* [deleteAt](deleteAt "deleteAt")
* [deleteRange](deleteRange "deleteRange")
* [diag_log](diag_log "diag log")
* [disableSerialization](disableSerialization "disableSerialization")
* [do](do "do")
* [echo](echo "echo")
* [else](else "else")
* [exitWith](exitWith "exitWith")
* [exp](exp "exp")
* [false](false "false")
* [find](find "find")
* [findIf](findIf "findIf")
* [finite](finite "finite")
* [floor](floor "floor")
* [forEach](forEach "forEach")
* [for](for "for")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [getUserInfo](getUserInfo "getUserInfo")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [getVariable](getVariable "getVariable") (namespace only)
* [if](if "if")
* [in](in "in")
* [isFinal](isFinal "isFinal")
* [joinString](joinString "joinString")
* [ln](ln "ln")
* [log](log "log")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [missionNamespace](missionNamespace "missionNamespace")
* [nil](nil "nil")
* [not](not "not")
* [parseNumber](parseNumber "parseNumber")
* [parseSimpleArray](parseSimpleArray "parseSimpleArray")
* [pi](pi "pi")
* [private](private "private")
* [pushBack](pushBack "pushBack")
* [pushBackUnique](pushBackUnique "pushBackUnique")
* [rad](rad "rad")
* [random](random "random")
* [resize](resize "resize")
* [reverse](reverse "reverse")
* [round](round "round")
* [scriptName](scriptName "scriptName")
* [select](select "select")
* [selectMax](selectMax "selectMax")
* [selectMin](selectMin "selectMin")
* [selectRandom](selectRandom "selectRandom")
* [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted")
* [set](set "set")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [setVariable](setVariable "setVariable") (namespace only)
* [sin](sin "sin")
* [sort](sort "sort")
* [splitString](splitString "splitString")
* [sqrt](sqrt "sqrt")
* [str](str "str")
* [switch](switch "switch")
* [tan](tan "tan")
* [tg](tg "tg")
* [then](then "then")
* [throw](throw "throw")
* [toArray](toArray "toArray")
* [toLower](toLower "toLower")
* [toLowerANSI](toLowerANSI "toLowerANSI")
* [toString](toString "toString")
* [toUpper](toUpper "toUpper")
* [toUpperANSI](toUpperANSI "toUpperANSI")
* [true](true "true")
* [try](try "try")
* [typeName](typeName "typeName")
* [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [uiNamespace](uiNamespace "uiNamespace")
* [waitUntil](waitUntil "waitUntil")
* [while](while "while")
* [with](with "with")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

## Mission Scripts Interaction

It is possible to interface with mission scripts that are not limited to the server scripts command set. There are two main approaches for this detailed below.  
One major thing to keep in mind is that both these approaches depend on mission scripts being present.
Which is not the case when a server is freshly started and didn't load a mission yet. So you need to account for the handlers not being present.

### CallExtension with Callbacks

[callExtension](callExtension "callExtension") being available offers the option to communicate through the Extension. As extension callbacks are executed in mission scripts.  
When the extension receives a request, it can trigger a callback to send information to be handled inside a mission script.  
Here is an example of a (pseudocode) extension utilizing this pattern for a "onPlayerJoinAttempt" event.

Extension code:

```
bool goodToGo = true;
bool goodToKick = false;
string kickReason = "";

RvExtensionArgs(string output, string method, string[] args)
{
	if (method == "joinRequest")
	{
		if (goodToGo)
		{
			goodToGo = false; // only once
			output.Append("ACCEPT");
			return;
		}

		if (goodToKick)
		{
			goodToKick = false; // only once
			output.Append("REFUSE");
			output.Append(kickReason);
			return;
		}

		// Tell our script handler about this
		callback("ext", "joinRequest", args[0]);

		output.Append("DELAY"); // wait till our script tells us what to do
	}

	if (method == "go")
		goodToGo = true;

	if (method == "kick")
	{
		goodToKick = true;
		if (args.Length >= 1)
			kickReason = args[0];
	}
}
```

The server config side looks like this

```
onPlayerJoinAttempt = " if (missionNamespace getVariable ['ext_ready', false]) then { ('extension' callExtension ['joinRequest', _this]) select 0 } else { 'ACCEPT' } ";
```

Notice how we specifically check for a missionNamespace variable to indicate whether the actual callback handler is ready.

Then we have this mission script:

<addMissionEventHandler> ["ExtensionCallback", {
"extension" <callExtension> ["go", []];
}];
ExtensionReady [=](a___b) <true>;

This does not actually implement any logic for handling player joins, but you can see how you could pass data through the callback and handle it accordingly.

### Call missionNamespace Functions

Since [getVariable](getVariable "getVariable") has become available, and [call](call "call") has already been available previously, this means we can now get functions from missionNamespace and execute them from our server scripts environment. Example:

Server config:

```
onPlayerJoinAttempt = " call (missionNamespace getVariable ['PlayerJoinHandler', {'ACCEPT'}]) ";
```

Mission script:

PlayerJoinHandler [=](a___b) {
<params> ["_playerId"];
"ACCEPT"; // return value
};

Note a major thing here, we call a function from server-side script, that uses [params](params "params"), even though params is a command that is not available to server side scripts.  
This is because we are executing a normal script function, inside the server side scripting environment.
The function was compiled in normal environment so it knew the script commands, they were compiled into the script function and thus they now work.  
But we are still executing in server environment.
Meaning if we execute things like [compile](compile "compile") the command itself will execute inside the server environment, and we wouldn't be able to compile a script containing [params](params "params") because the server environment would not know the script command.  
  
This also applies in the opposite direction. Mission scripts cannot use server side scripting commands, but if the mission script [compiles](compile "compile") a new script, we could be using server commands like "kick" or "ban".  
  
Care must be taken with scripting like this, it is best to do as little logic as possible in script functions that are accessed this way.
There might be many bugs here that likely will not get fixed. The basics work, so keep it basic.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Server_Side_Scripting&oldid=352343>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")