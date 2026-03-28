From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns true if the trigger has been activated.

Multiplayer:
:   ⚠

    The trigger could be [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") or remote but the result returned by this command will be for the trigger activated status on the client that executed the command.
    See [createTrigger](createTrigger "createTrigger") for more information.

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")

### Syntax

Syntax:
:   triggerActivated trigger

Parameters:
:   trigger: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (triggerActivated trg1) <then> { <hint> "trigger trg1 activated!" };

### Additional Information

See also:
:   [setTriggerActivation](setTriggerActivation "setTriggerActivation") [triggerActivation](triggerActivation "triggerActivation") [triggerInterval](triggerInterval "triggerInterval") [setTriggerInterval](setTriggerInterval "setTriggerInterval") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled") [createTrigger](createTrigger "createTrigger")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=triggerActivated&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[MisterGoodson](offline_stub "User:MisterGoodson") - [c](offline_stub "Special:Contributions/MisterGoodson")
:   Posted on Jun 09, 2015 - 14:50 (UTC)
:   If the trigger already activated at least once, triggerActivated will only return false if trigger is set to activate Repeatedly.  
    In other words, a trigger set to activate Once will always return true once activated at least once (even if trigger is no longer activated).

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 13, 2020 - 10:50 (UTC)
:   The engine does not provide a precise way of detecting which player activated the trigger.
    The trigger has a default [triggerInterval](triggerInterval "triggerInterval") of ~0.5 seconds, so every half a second it checks if there is anyone in the zone.
    There could be 100 people in the zone on the next scan, which one was the first? There is simply no data for this.
    You can make an imprecise guess by taking 1st person from [thisList](thisList "thisList") or [list](list "list"). Also you should do it on server only trigger.
    This will still not guarantee that person first on the list is the one who was first to activate trigger, but on balance will probably be the one.

Retrieved from "<https://community.bistudio.com/wiki?title=triggerActivated&oldid=352701>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")