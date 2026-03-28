From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enables / disables simulation for the given entity, e.g its animation and physics; it will still be able to take damage and report enemies.
    This command will affect entity simulation only [locally](local "local").
    For a global and JIP enabled alternative, see [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   entity enableSimulation state

Parameters:
:   entity: [Object](Object "Object")
:   state: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> enableSimulation <false>;

### Additional Information

See also:
:   [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") [simulationEnabled](simulationEnabled "simulationEnabled") [enableDynamicSimulationSystem](enableDynamicSimulationSystem "enableDynamicSimulationSystem") [dynamicSimulationSystemEnabled](dynamicSimulationSystemEnabled "dynamicSimulationSystemEnabled") [enableDynamicSimulation](enableDynamicSimulation "enableDynamicSimulation") [dynamicSimulationEnabled](dynamicSimulationEnabled "dynamicSimulationEnabled") [setDynamicSimulationDistance](setDynamicSimulationDistance "setDynamicSimulationDistance") [dynamicSimulationDistance](dynamicSimulationDistance "dynamicSimulationDistance") [setDynamicSimulationDistanceCoef](setDynamicSimulationDistanceCoef "setDynamicSimulationDistanceCoef") [dynamicSimulationDistanceCoef](dynamicSimulationDistanceCoef "dynamicSimulationDistanceCoef") [triggerDynamicSimulation](triggerDynamicSimulation "triggerDynamicSimulation") [canTriggerDynamicSimulation](canTriggerDynamicSimulation "canTriggerDynamicSimulation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableSimulation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tyrspawn](offline_stub "User:Tyrspawn") - [c](offline_stub "Special:Contributions/Tyrspawn")
:   Posted on Jul 20, 2011 - 04:39 (UTC)
:   ⓘ

    The following only applies to Arma 2 before a certain patch, in which such changes have been integrated in the game code.

    Nou/Jaynus have discovered something quite important about the Arma 2 engine:

    Orient yourself to the enableSimulation command in Arma 2:

    If simulation is disabled on objects (this enablesimulation false), they do not send updates across the network, drastically reducing traffic across the network by an order of magnitude. What this means in practicality is that it is possible to have huge mission maker created cities with no or negligible impact on mission performance. Mission placed objects is the most common cause of performance woes - so this is huge news, and was previously undocumented, both on the BIS wiki and elsewhere.

    There are some quirks.

    While an object which has enableSimulation false set on it will take damage, it will not display any animations or damage states until enableSimulation is enabled back onto it. If you want to disable simulation on a unit and then show it as dieing once it is hit or damaged, add an eventhandler onto it which enables simulation on the object when it is hit or killed. Hit handler for best visual, killed handler for best performance.

    This discovery will be the basis of a new unit caching script by Jaynus.

    This also has importance in a technical sense: bandwith is the most significant factor in mission performance. The lower the server bandwith, the better the performance.

[Rocket](offline_stub "User:Rocket") - [c](offline_stub "Special:Contributions/Rocket")
:   Posted on Sep 08, 2011 - 14:20 (UTC)
:   Objects with disabled simulation are not calculated for lightsources beyond the global light (moon/sun), so any light sources you create will not light them.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 21, 2014 - 15:33 (UTC)
:   Units that have been previously subjected to enableSimulation false; or [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") false; may stay unrecognised for a long time even after simulation was re-enabled, returning [objNull](objNull "objNull") as [cursorTarget](cursorTarget "cursorTarget"). Force revealing units with [reveal](reveal "reveal") command usually solves the problem. For example:

    { <player> <reveal> [_x](Magic_Variables#x) } <forEach> <allUnits>;

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on May 23, 2015 - 16:28 (UTC)
:   After using **enableSimulation** [false](false "false") or [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") [false](false "false") on an object, [setPos](setPos "setPos") will still update its position across the network in MP.

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Dec 02, 2015 - 18:55 (UTC)
:   After using enableSimulation false or enableSimulationGlobal false on a vehicle (car, helo), don't forget to re-enable simulation on this vehicle before a player jumps into it. Otherwise, he will be stuck in it, with a black screen and no way to escape!

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 01, 2016 - 16:52 (UTC)
:   Since **Arma 3 1.56** the object can also be returned with [cursorObject](cursorObject "cursorObject") even if the simulation is not enabled.

Retrieved from "<https://community.bistudio.com/wiki?title=enableSimulation&oldid=376579>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")