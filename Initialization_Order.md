From Bohemia Interactive Community

(Redirected from [Initialization Order](index "Initialization Order"))  

Categories: [Mission Editing](offline_stub "Category:Mission Editing")[Scripting Topics](offline_stub "Category:Scripting Topics")

Whenever a mission is launched (or [joined](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") in Multiplayer) certain tasks are performed to ensure the mission's various components are initialised correctly and that everyone is synced in multiplayer games (particularly [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") players).
Initialisation order refers to the order in which those tasks are executed and it is important to take into account when setting up the start of a mission.

[Event Scripts](Event_Scripts "Event Scripts") are a key part of a mission's initialisation order and will be utilised often when working with [SQF](SQF_Syntax "SQF Syntax").

Key

| Item | Meaning |
| --- | --- |
|  | Single Player Only |
|  | Multiplayer Only |
|  | Order is not guaranteed |

Take note that the order of initialisation is different in single player and multiplayer environments. If an entry is unmarked then it applies to both.

ⓘ

In multiplayer the following is relevant to every machine including the server and [headless clients](Arma_3__Headless_Client "Arma 3: Headless Client").
If the server is non-dedicated then it should be considered both a server and client.

## Arma 3

Order of Initialisation (From First to Last)

| Task | Applies To | JIP | Related To | Exec Environment | Notes |
| --- | --- | --- | --- | --- | --- |
| Functions with *recompile* attribute are recompiled | All | Checked | [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library") |  |  |
| Functions with *preInit* attribute are called | All | Checked | [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library") | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") |  |
| Object Init Event Handlers are called | All | Unchecked |  | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") |  |
| Expressions of Eden Editor entity attributes are called | Server | Unchecked | [Eden Editor: Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | <isPlayer> _entity does not return [true](true "true") immediately. Once the entity has become a [player](player "player"), it is transfered to the client. |
| Object initialisation fields are called | All | Checked |  | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") |  |
| [init.sqs](Event_Scripts#init.sqs "Event Scripts") is executed | Singleplayer | N/A | [Event Scripts](Event_Scripts "Event Scripts") |  |  |
| [init.sqf](Event_Scripts#init.sqf "Event Scripts") is executed | Singleplayer | N/A | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler")[[1]](#cite_note-enginewaits-1) |  |
| Expressions of Eden Editor scenario attributes are called | All | Checked | [Eden Editor: Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | [player](player "player") is not available immediately. |
| Persistent functions are called | Client | Checked | [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution"), [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP") |  |  |
| Modules are initialised | All | Unchecked |  |  | Modules with `isTriggerActivated = 0` execute their functions in scheduled environment |
| [initServer.sqf](Event_Scripts#initServer.sqf "Event Scripts") is executed | Server | N/A | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |
| [initPlayerLocal.sqf](Event_Scripts#initPlayerLocal.sqf "Event Scripts") is executed | Client | Checked | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |
| [initPlayerServer.sqf](Event_Scripts#initPlayerServer.sqf "Event Scripts") is executed on the server | Client | Checked | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |
| Functions with *postInit* attribute are called | All | Checked | [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler")[[1]](#cite_note-enginewaits-1) |  |
| "BIS_fnc_init" variable is set to true | All | Checked | [Arma 2: Functions Library](Arma_2__Functions_Library "Arma 2: Functions Library") |  |  |
| [init.sqs](Event_Scripts#init.sqs "Event Scripts") is executed | Multiplayer | Checked | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |
| [init.sqf](Event_Scripts#init.sqf "Event Scripts") is executed | Multiplayer | Checked | [Event Scripts](Event_Scripts "Event Scripts") | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |

1. ↑ [1.0](#cite_ref-enginewaits_1-0) [1.1](#cite_ref-enginewaits_1-1) Note **in single player** that while the environment is [Scheduled](Scheduler#Scheduled_Environment "Scheduler") ([canSuspend](canSuspend "canSuspend") returns true), the engine seems to wait until the script is done executing, essentially behaving similarly to an [Unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") - infinite loops will freeze the game, [uiSleep](uiSleep "uiSleep") may pause the game for up to ~20s (postInit), [waitUntil](waitUntil "waitUntil") can cause catastrophic issues, etc.

Retrieved from "<https://community.bistudio.com/wiki?title=Initialisation_Order&oldid=373629>"

[Categories](offline_stub "Special:Categories"):

* [Mission Editing](offline_stub "Category:Mission Editing")
* [Scripting Topics](offline_stub "Category:Scripting Topics")