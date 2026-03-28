From Bohemia Interactive Community

(Redirected from [Arma 3 Remote Execution](index "Arma 3 Remote Execution"))  

Categories: [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")[Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Remote Execution is one of the cornerstones of [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting") in Arma 3. It is primarily needed to properly use commands that have *local effect* ([LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")) or only take *local arguments* ([LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")) in multiplayer.

## Remote Execution Framework

The Remote Execution Framework currently consists of five commands:

* [remoteExec](remoteExec "remoteExec")
* [remoteExecCall](remoteExecCall "remoteExecCall")
* [remoteExecutedOwner](remoteExecutedOwner "remoteExecutedOwner")
* [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted")
* [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP")

Furthermore, the framework encompasses an optional config entry to manage security settings: [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec").

ⓘ

While primarily designed and used for multiplayer, [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") also work in singleplayer; the behaviour is the same as in multiplayer.

## Use Case Example

To understand why remote execution is needed and what it is used for, consider the following use case example: Let's say we want to use [hint](hint "hint") to display an announcement to all the players in our multiplayer mission at the same time.

We already know how to use the [hint](hint "hint") command:

<hint> "You have 5 minutes left!"; // Normal use of hint.

The problem is that [hint](hint "hint") only has *local effect*. This means that only the machine where [hint](hint "hint") is executed will display our "You have 5 minutes left!" message.
But we do not want to display our message to just a single player, we want to display our message to every player.

So in order to solve this problem, we need to make use of remote execution:

"You have 5 minutes left!" <remoteExec> ["hint"]; // remote execution of hint.
"You have 5 minutes left!" <remoteExec> ["hint", 0]; // identical to the line above

Now all machines that are taking part in our multiplayer session will execute <hint> "You have 5 minutes left!";, which means that our message will be displayed to every player at the same time - and we have achieved our goal.

ⓘ

If it is available, information about the multiplayer behaviour of a function / command can be found at the top of the documentation page of that function / command. Look for these icons: [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting"), [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting"), [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting"), [GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") and [SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting"). Hover above the icons to view a tooltip explaining what each icon means.

## Environment

[Execution in Scheduled Environment](Scheduler "Scheduler")

|  | [Commands](offline_stub "Category:Scripting Commands") | [Functions](offline_stub "Category:Functions") |
| --- | --- | --- |
| [remoteExec](remoteExec "remoteExec") | [Unchecked](Scheduler#Unscheduled_Environment "Unchecked") | [Checked](Scheduler#Scheduled_Environment "Checked") |
| [remoteExecCall](remoteExecCall "remoteExecCall") | [Unchecked](Scheduler#Unscheduled_Environment "Unchecked") | [Unchecked](Scheduler#Unscheduled_Environment "Unchecked") |

## History

Prior to [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") there was no engine based remote execution. The only officially supported way to execute code on a non-local machine was provided in the form of [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP"). This scripted framework suffered from several issues, mainly poor network traffic optimization and insufficient security control. The network traffic was optimized in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.46") [1.46](offline_stub "Category:Introduced with Arma 3 version 1.46"), but the security issues of the scripted framework could not be fixed properly.

To fully address these issues, remote execution was implemented directly into the game engine, with [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") introducing two new script commands - [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall") - as well as a new [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec"), finally allowing for proper and secure remote execution from all machines.

As of [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54"), [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") has been rewritten to internally use [remoteExec](remoteExec "remoteExec") and [remoteExecCall](remoteExecCall "remoteExecCall"), retaining full backwards compatibility and enabling it to work with the updated [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec"). **Despite this, [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") is now deprecated and should no longer be used!**

## Advanced Techniques & Functionality Insight

### JIP Queue

When a command or function is executed through [remoteExec](remoteExec "remoteExec") or [remoteExecCall](remoteExecCall "remoteExecCall"), it can be flagged as persistent. If it is flagged, the statement is stored in the JIP queue on the server (under its unique JIP ID). When a player joins a multiplayer session that has already started (JIP stands for *Join-In-Progress*), all entries stored in the JIP queue are executed on that player's machine.

#### Overwriting JIP message in the queue

Every JIP message is stored in the queue. If you need to overwrite the JIP message with another message, use the same JIP id for the new message. This way the new message will be stored in the queue under the provided id and will overwrite the previously stored message that used the same id.

#### Deleting JIP message from the queue

To remove a specific JIP message from the queue call the remoteExec with function/command name set to an empty string, the JIP id of the message you want to remove and no other params.

<remoteExec> ["", "JIPid"];

### Validity Verification

The validity of a remote execution request is verified in two steps:

1. When the request is initiated (issued from a client machine)
2. Before the server broadcasts the request

If the request is initialized directly from the server, step 1 is skipped (this also applies to hosted servers).

A remote execution request has to meet the following criteria to be considered valid:

1. The input parameters must be defined properly
2. The function / command must exist on the machine
3. The function / command must be allowed by [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec"): Remote execution must either be fully allowed (`mode = 2`) or the particular function / command must be whitelisted.
4. If JIP is used, JIP must be allowed by [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec") (`jip = 1`)

If any of these conditions is not met, the remote execution request is blocked.

## See Also

* [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")
* [Multiplayer Scripting Commands](offline_stub "Category:Command Group: Multiplayer")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Remote_Execution&oldid=352065>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Remote Execution](offline_stub "Category:Arma 3: Remote Execution")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")