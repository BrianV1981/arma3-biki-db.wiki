From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Defines trigger condition, activation and deactivation statements. Trigger condition has to return [Boolean](Boolean "Boolean"). [true](true "true") will activate the trigger, [false](false "false") will deactivate it (only if activation is set to repeat). [thisList](thisList "thisList") returns the same result as [list](list "list") command, which includes all entities in the trigger area that are capable of activating the trigger. Dead entities are excluded as well as crew in vehicles, vehicles themselves are included.

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")

### Syntax

Syntax:
:   trigger setTriggerStatements [condition, activation, deactivation]

Parameters:
:   trigger: [Object](Object "Object") - trigger object
:   condition: [String](String "String") - code containing trigger condition. Special variables available here:

    * [this](Magic_Variables#this_2 "Magic Variables") ([Boolean](Boolean "Boolean")) - detection event
    * [thisTrigger](thisTrigger "thisTrigger") ([Object](Object "Object")) - trigger instance
    * [thisList](thisList "thisList") ([Array](Array "Array")) - array of all detected entities
:   activation: [String](String "String") - code that is executed when the trigger is activated. Special variables available here:

    * [thisTrigger](thisTrigger "thisTrigger") ([Object](Object "Object")) - trigger instance
    * [thisList](thisList "thisList") ([Array](Array "Array")) - array of all detected entities
:   deactivation: [String](String "String") - code that is executed when the trigger is deactivated. Special variable available here:

    * [thisTrigger](thisTrigger "thisTrigger") ([Object](Object "Object")) - trigger instance

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _trg setTriggerStatements ["this", "hint 'trigger on'", "hint 'trigger off'"];

### Additional Information

See also:
:   [triggerStatements](triggerStatements "triggerStatements") [createTrigger](createTrigger "createTrigger") [setTriggerActivation](setTriggerActivation "setTriggerActivation") [setTriggerArea](setTriggerArea "setTriggerArea") [setTriggerText](setTriggerText "setTriggerText") [setTriggerTimeout](setTriggerTimeout "setTriggerTimeout") [setTriggerType](setTriggerType "setTriggerType") [this](Magic_Variables#this_2 "Magic Variables") [thisList](thisList "thisList") [thisTrigger](thisTrigger "thisTrigger") [triggerInterval](triggerInterval "triggerInterval") [setTriggerInterval](setTriggerInterval "setTriggerInterval") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTriggerStatements&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Scifer](offline_stub "User:Scifer (page does not exist)") - [c](offline_stub "Special:Contributions/Scifer")
:   Posted on Mar 14, 2011 - 20:52 (UTC)
:   An array with three arguments is mandatory for this function.

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Sep 16, 2014 - 17:41 (UTC)
:   Magic variable *thisList* does not contain dead units.

Retrieved from "<https://community.bistudio.com/wiki?title=setTriggerStatements&oldid=330079>"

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