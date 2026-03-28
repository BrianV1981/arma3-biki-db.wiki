< [Lou Montana](offline_stub "User:Lou Montana")(Redirected from [Lou Montana's Sandbox](offline_stub "Lou Montana's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

ⓘ

To go on [Initialisation Order](Initialisation_Order "Initialisation Order").

Order of Initialisation (use column sorting for respective machine order)

| Task | Exec Environment | Machine | | | | |
| --- | --- | --- | --- | --- | --- | --- |
| Single Player | Dedicated Server | Hosted Server | Multiplayer Client | [JIP](Multiplayer_Scripting#join-in-progress-multiplayer-scripting) MP Client |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `recompile` [attribute](Arma_3__Functions_Library#attributes-3-arma-3-functions-library) are recompiled | N/A | 1 | 1 | 1 | 1 | 1 |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `preInit` [attribute](Arma_3__Functions_Library#attributes-3-arma-3-functions-library) are called | [Unscheduled](Scheduler#unscheduled-environment-scheduler) | 2 | 2 | 2 | 2 | 2 |
| Object Init Event Handlers are called | [Unscheduled](Scheduler#unscheduled-environment-scheduler) | 3 | 3 | 3 | 3 | Unchecked |
| Expressions of [Eden Editor entity attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") are called[[1]](#cite-note-isplayer-1) | [Unscheduled](Scheduler#unscheduled-environment-scheduler) | 4 | 4 | 4 | Unchecked | Unchecked |
| Object initialisation fields are called | [Unscheduled](Scheduler#unscheduled-environment-scheduler) | 5 | 5 | 5 | 4 | 3 |
| [init.sqs](Event_Scripts#initsqs-event-scripts) is executed |  | 6 |  |  |  |  |
| [init.sqf](Event_Scripts#initsqf-event-scripts) is executed | [Scheduled](Scheduler#scheduled-environment-scheduler)[[2]](#cite-note-enginewaits-2) |  |  |  |  |  |
| Expressions of [Eden Editor scenario attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes") are called[[3]](#cite-note-playercommandnotavailable-3) | [Unscheduled](Scheduler#unscheduled-environment-scheduler) |  |  |  |  |  |
| Persistent functions are called |  |  |  |  |  |  |
| [Modules](Modules "Modules") are initialised |  |  |  |  |  | Unchecked |
| [initServer.sqf](Event_Scripts#initserversqf-event-scripts) is executed | [Scheduled](Scheduler#scheduled-environment-scheduler) |  |  |  | N/A | N/A |
| [initPlayerLocal.sqf](Event_Scripts#initplayerlocalsqf-event-scripts) is executed | [Scheduled](Scheduler#scheduled-environment-scheduler) |  | N/A |  |  |  |
| [initPlayerServer.sqf](Event_Scripts#initplayerserversqf-event-scripts) is executed on the server | [Scheduled](Scheduler#scheduled-environment-scheduler) |  | N/A | ?? |  |  |
| [Functions](Arma_3__Functions_Library "Arma 3: Functions Library") with `postInit` [attribute](Arma_3__Functions_Library#attributes-3-arma-3-functions-library) are called | [Scheduled](Scheduler#scheduled-environment-scheduler)[[2]](#cite-note-enginewaits-2) |  |  |  |  |  |
| [init.sqs](Event_Scripts#initsqs-event-scripts) is executed | [Scheduled](Scheduler#scheduled-environment-scheduler) |  |  |  |  |  |
| [init.sqf](Event_Scripts#initsqf-event-scripts) is executed | [Scheduled](Scheduler#scheduled-environment-scheduler) |  |  |  |  |  |
| [remoteExec](remoteExec "remoteExec")'s [JIP](Multiplayer_Scripting#join-in-progress-multiplayer-scripting) queue | N/A | N/A | N/A | N/A | N/A | 42 |
| *Scenario going* | N/A |  |  |  |  |  |
| [exit.sqf](Event_Scripts#exitsqf-event-scripts) |  |  |  |  |  |  |
| [exit.sqs](Event_Scripts#exitsqs-event-scripts) |  |  |  |  |  |  |
| ["Ended" Mission Event Handler](Arma_3__Mission_Event_Handlers#ended-arma-3-mission-event-handlers) |  |  |  |  |  |  |
| ["MPEnded" Mission Event Handler](Arma_3__Mission_Event_Handlers#mpended-arma-3-mission-event-handlers) |  |  |  |  |  |  |

## See Also

* [Arma 3: Functions Library](Arma_3__Functions_Library "Arma 3: Functions Library")
* [Arma 3: Remote Execution](Arma_3__Remote_Execution "Arma 3: Remote Execution"), [BIS_fnc_MP](BIS_fnc_MP "BIS fnc MP")
* [Eden Editor: Configuring Attributes](Eden_Editor__Configuring_Attributes "Eden Editor: Configuring Attributes")
* [Event Scripts](Event_Scripts "Event Scripts")
* [Scheduler](Scheduler "Scheduler")

1. [↑](#cite-ref-isplayer-1-0) <isPlayer> _entity does not return [true](true "true") immediately. Once the entity has become a [player](player "player"), it is transferred to the client.
2. ↑ [2.0](#cite-ref-enginewaits-2-0) [2.1](#cite-ref-enginewaits-2-1) Note **in single player** that while the environment is [Scheduled](Scheduler#scheduled-environment-scheduler) ([canSuspend](canSuspend "canSuspend") returns true), the engine seems to wait until the script is done executing, essentially behaving similarly to an [Unscheduled environment](Scheduler#unscheduled-environment-scheduler) - infinite loops will freeze the game, [uiSleep](uiSleep "uiSleep") may pause the game for up to ~20s (postInit), [waitUntil](waitUntil "waitUntil") can cause catastrophic issues, etc.
3. [↑](#cite-ref-playercommandnotavailable-3-0) [player](player "player") is not available immediately.

Retrieved from "<https://community.bistudio.com/wiki?title=User:Lou_Montana/Sandbox&oldid=353415>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")