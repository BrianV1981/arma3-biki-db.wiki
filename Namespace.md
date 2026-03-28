From Bohemia Interactive Community

Categories: [Data Types](offline_stub "Category:Data Types")[Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

A Namespace is a container for [Variables](Variables "Variables").
Any [global](Variables#Scopes "Variables") variable is always part of exactly one namespace - another namespace may contain a variable with the same [Identifier](Identifier "Identifier"), but they remain two distinct independent variables.
Scripts and functions are always executed in the context of some namespace.

The default namespace is the [missionNamespace](missionNamespace "missionNamespace").

## Namespaces

| Game | Namespace | Description | Lifetime |
| --- | --- | --- | --- |
| [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [missionNamespace](missionNamespace "missionNamespace") | The global namespace of the mission. Every mission has its own [missionNamespace](missionNamespace "missionNamespace"). | Mission duration |
| [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [parsingNamespace](parsingNamespace "parsingNamespace") | The global namespace attached to the [Config Parser](PreProcessor_Commands "PreProcessor Commands"). | Game session |
| [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [uiNamespace](uiNamespace "uiNamespace") | The global namespace attached to the user interface. | Game session |
| [tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") | [profileNamespace](profileNamespace "profileNamespace") | The global namespace attached to the user profile. | [Profile](Profile "Profile") lifetime |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") | [localNamespace](localNamespace "localNamespace") | This namespace is like the [missionNamespace](missionNamespace "missionNamespace"), except that its variables can not be sent over network (e.g. with [publicVariable](publicVariable "publicVariable")) or serialised. | Mission duration |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") | [serverNamespace](serverNamespace "serverNamespace") | The namespace used by [Server Event Handlers](ArmA__Armed_Assault__Server_Side_Scripting "ArmA: Armed Assault: Server Side Scripting"). This namespace is only available on servers. | Game session |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") | [missionProfileNamespace](missionProfileNamespace "missionProfileNamespace") | This namespace is like [profileNamespace](profileNamespace "profileNamespace") but is also attached to a [missionName](missionName "missionName") or [missionGroup](Description.ext#missionGroup "Description.ext"). Automatically loaded before [init.sqf](Event_Scripts#init.sqf "Event Scripts"). | [Profile](Profile "Profile") lifetime |

## Serialisation

Only the [missionNamespace](missionNamespace "missionNamespace") is serialised, as in only the variables from this namespace are saved when the game is saved (e.g. with [saveGame](saveGame "saveGame")) and loaded when the game is loaded (e.g. with [loadGame](loadGame "loadGame")).
This is also the reason the game will complain that one should use [disableSerialization](disableSerialization "disableSerialization") when storing UI variables in [missionNamespace](missionNamespace "missionNamespace") - UI elements are temporary and therefore exempt from serialisation by default.

## Scripting

Interacting with namespaces is not difficult:

* The [getVariable](getVariable "getVariable") and [setVariable](setVariable "setVariable") commands can be used to work with variables from different namespaces.
* The [with](with "with")-[do](do "do") construct can be used to switch the context of an entire code block to another namespace.
* The [currentNamespace](currentNamespace "currentNamespace") command can be used to obtain the namespace which the calling script is running in.

Retrieved from "<https://community.bistudio.com/wiki?title=Namespace&oldid=369024>"

[Categories](offline_stub "Special:Categories"):

* [Data Types](offline_stub "Category:Data Types")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")