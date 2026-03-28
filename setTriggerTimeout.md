From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Defines the time between condition satisfaction and trigger activation (randomly from min to max, with an average value mid). If the last argument is true, the condition must be fullfilled all the time.   
      
    For a normal trigger, *min*, *mid* and *max* are used to generate random duration according to [Gaussian Distribution](https://en.wikipedia.org/wiki/Normal_distribution)[[1]](#cite_note-1). For a "Seized" type of trigger, the duration value is generated using side ruling power

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")

### Syntax

Syntax:
:   trigger setTriggerTimeout [min, mid, max, interruptable]

Parameters:
:   trigger: [Object](Object "Object")
:   min: [Number](Number "Number")
:   mid: [Number](Number "Number")
:   max: [Number](Number "Number")
:   interruptable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _trigger setTriggerTimeout [5, 10, 7, <false>];

### Additional Information

See also:
:   [triggerTimeout](triggerTimeout "triggerTimeout") [triggerTimeoutCurrent](triggerTimeoutCurrent "triggerTimeoutCurrent") [createTrigger](createTrigger "createTrigger") [setTriggerActivation](setTriggerActivation "setTriggerActivation") [setTriggerArea](setTriggerArea "setTriggerArea") [setTriggerStatements](setTriggerStatements "setTriggerStatements") [setTriggerText](setTriggerText "setTriggerText") [setTriggerType](setTriggerType "setTriggerType") [triggerInterval](triggerInterval "triggerInterval") [setTriggerInterval](setTriggerInterval "setTriggerInterval") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTriggerTimeout&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

1. [↑](#cite_ref-1) Technically, it is a rescaled [Bates distribution](https://en.wikipedia.org/wiki/Bates_distribution) with n = 4. The distribution is split in two at its midpoint and scaled linearly such that its maximum lies at the specified midpoint.

Retrieved from "<https://community.bistudio.com/wiki?title=setTriggerTimeout&oldid=337985>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")