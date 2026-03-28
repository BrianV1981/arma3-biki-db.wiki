From Bohemia Interactive Community

(Redirected from [enableCoPilot](index "enableCoPilot"))

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.01") [1.01](offline_stub "Category:Introduced with Take On Helicopters version 1.01")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enables copilot actions, toggles availability of the actions related to copilots, such as taking over controls, suspending controls, etc. This command triggers the "ControlsShifted" event handler.

Multiplayer:
:   Execute this command globally (e.g with [remoteExec](remoteExec "remoteExec")) to have it synced on all clients.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle enableCopilot enable

Parameters:
:   vehicle: [Object](Object "Object") - vehicle on which to toggle copilot actions
:   enable: [Boolean](Boolean "Boolean") - enable or disable

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <if> ([!](__a)<isCopilotEnabled> myHeli) <then>
    {
    myHeli enableCopilot <true>;
    };

### Additional Information

See also:
:   [isCopilotEnabled](isCopilotEnabled "isCopilotEnabled") [currentPilot](currentPilot "currentPilot")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableCopilot&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-02-17

[Strangepete](offline_stub "User:Strangepete")
:   Only enables the user actions, not who is in control - pilot can lock or unlock co-pilot controls in multiplayer while still true.

    * Actions: [LockVehicleControl](Arma_3__Actions#LockVehicleControl "Arma 3: Actions"), [UnlockVehicleControl](Arma_3__Actions#UnlockVehicleControl "Arma 3: Actions"), [SuspendVehicleControl](Arma_3__Actions#SuspendVehicleControl "Arma 3: Actions") and [TakeVehicleControl](Arma_3__Actions#TakeVehicleControl "Arma 3: Actions")
    * You can use the [Arma 3 Event Handler - ControlsShifted](Arma_3__Event_Handlers#ControlsShifted "Arma 3: Event Handlers") to detect [Take](Arma_3__Actions#TakeVehicleControl "Arma 3: Actions") and [Release](Arma_3__Actions#SuspendVehicleControl "Arma 3: Actions") actions.

Retrieved from "<https://community.bistudio.com/wiki?title=enableCopilot&oldid=369225>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.01](offline_stub "Category:Introduced with Take On Helicopters version 1.01")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")