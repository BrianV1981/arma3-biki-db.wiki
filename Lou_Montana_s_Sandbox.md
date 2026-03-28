From Bohemia Interactive Community

< [Lou Montana](offline_stub "User:Lou Montana")(Redirected from [Lou Montana's Sandbox](index "Lou Montana's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

ⓘ

To go on [Initialisation Order](Initialisation_Order "Initialisation Order").

Order of Initialisation (use column sorting for respective machine order)

| Task | Exec Environment | Machine | | | | |
| --- | --- | --- | --- | --- | --- | --- |
| Single Player | Dedicated Server | Hosted Server | Multiplayer Client | [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") MP Client |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `recompile` [attribute](Arma_3__Functions_Library#Attributes_3 "Arma 3: Functions Library") are recompiled | N/A | 1 | 1 | 1 | 1 | 1 |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `preInit` [attribute](Arma_3__Functions_Library#Attributes_3 "Arma 3: Functions Library") are called | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | 2 | 2 | 2 | 2 | 2 |
| Object Init Event Handlers are called | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | 3 | 3 | 3 | 3 | Unchecked |
| Expressions of [Eden Editor entity attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") are called[[1]](#cite_note-isPlayer-1) | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | 4 | 4 | 4 | Unchecked | Unchecked |
| Object initialisation fields are called | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") | 5 | 5 | 5 | 4 | 3 |
| [init.sqs](Event_Scripts#init.sqs "Event Scripts") is executed |  | 6 |  |  |  |  |
| [init.sqf](Event_Scripts#init.sqf "Event Scripts") is executed | [Scheduled](Scheduler#Scheduled_Environment "Scheduler")[[2]](#cite_note-enginewaits-2) |  |  |  |  |  |
| Expressions of [Eden Editor scenario attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") are called[[3]](#cite_note-playerCommandNotAvailable-3) | [Unscheduled](Scheduler#Unscheduled_Environment "Scheduler") |  |  |  |  |  |
| Persistent functions are called |  |  |  |  |  |  |
| [Modules](Modules "Modules") are initialised |  |  |  |  |  | Unchecked |
| [initServer.sqf](Event_Scripts#initServer.sqf "Event Scripts") is executed | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |  |  | N/A | N/A |
| [initPlayerLocal.sqf](Event_Scripts#initPlayerLocal.sqf "Event Scripts") is executed | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  | N/A |  |  |  |
| [initPlayerServer.sqf](Event_Scripts#initPlayerServer.sqf "Event Scripts") is executed on the server | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  | N/A | ?? |  |  |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `postInit` [attribute](Arma_3__Functions_Library#Attributes_3 "Arma 3: Functions Library") are called | [Scheduled](Scheduler#Scheduled_Environment "Scheduler")[[2]](#cite_note-enginewaits-2) |  |  |  |  |  |
| [init.sqs](Event_Scripts#init.sqs "Event Scripts") is executed | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |  |  |  |  |
| [init.sqf](Event_Scripts#init.sqf "Event Scripts") is executed | [Scheduled](Scheduler#Scheduled_Environment "Scheduler") |  |  |  |  |  |
| [remoteExec](remoteExec "remoteExec")'s [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") queue | N/A | N/A | N/A | N/A | N/A | 42 |
| *Scenario going* | N/A |  |  |  |  |  |
| [exit.sqf](Event_Scripts#exit.sqf "Event Scripts") |  |  |  |  |  |  |
| [exit.sqs](Event_Scripts#exit.sqs "Event Scripts") |  |  |  |  |  |  |
| ["Ended" Mission Event Handler](Arma_3__Mission_Event_Handlers#Ended "Arma 3: Mission Event Handlers") |  |  |  |  |  |  |
| ["MPEnded" Mission Event Handler](Arma_3__Mission_Event_Handlers#MPEnded "Arma 3: Mission Event Handlers") |  |  |  |  |  |  |

## See Also

* [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library")
* [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution"), [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP")
* [Eden Editor: Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes")
* [Event Scripts](Event_Scripts "Event Scripts")
* [Scheduler](Scheduler "Scheduler")

1. [↑](#cite_ref-isPlayer_1-0) <isPlayer> _entity does not return [true](true "true") immediately. Once the entity has become a [player](player "player"), it is transferred to the client.
2. ↑ [2.0](#cite_ref-enginewaits_2-0) [2.1](#cite_ref-enginewaits_2-1) Note **in single player** that while the environment is [Scheduled](Scheduler#Scheduled_Environment "Scheduler") ([canSuspend](canSuspend "canSuspend") returns true), the engine seems to wait until the script is done executing, essentially behaving similarly to an [Unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler") - infinite loops will freeze the game, [uiSleep](uiSleep "uiSleep") may pause the game for up to ~20s (postInit), [waitUntil](waitUntil "waitUntil") can cause catastrophic issues, etc.
3. [↑](#cite_ref-playerCommandNotAvailable_3-0) [player](player "player") is not available immediately.

Retrieved from "<https://community.bistudio.com/wiki?title=User:Lou_Montana/Sandbox&oldid=353415>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")