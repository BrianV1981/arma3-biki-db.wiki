From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/f/f2/setTriggerArea.jpg/300px-setTriggerArea.jpg)](offline_stub)

    Trigger axis a, b and c (*half* of their x, y and z dimensions)

    Defines the area monitored by the given trigger. The area could be either rectangular or elliptical.

    ⓘ

    Just like with a and b dimensions, c dimension will alter area in opposite directions from the trigger position along z axis. Therefore if the trigger position is on the surface, half of the trigger area will be above the surface and half below. To place the whole area above the surface, adjust trigger position (move it up c meters). If c is not specified or <= 0, the trigger's height is considered infinite like 2D triggers.

Groups:
:   [Triggers](offline_stub "Category:Command Group: Triggers")

### Syntax

Syntax:
:   trigger setTriggerArea [a, b, angle, isRectangle, c]

Parameters:
:   trigger: [Object](Object "Object") - object of the type "EmptyDetector"
:   a: [Number](Number "Number") - trigger area X size / 2, in meters
:   b: [Number](Number "Number") - trigger area Y size / 2, in meters
:   angle: [Number](Number "Number") - trigger area rotation in degrees
:   isRectangle: [Boolean](Boolean "Boolean") - [true](true "true") if rectangle

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
:   c: [Number](Number "Number") - (Optional, default -1) trigger area Z size / 2, in meters. -1 for infinite height

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _trigger setTriggerArea [100, 50, 45, <false>];

Example 2:
:   _trigger setTriggerArea [100, 50, 45, <false>, 100];

Example 3:
:   _trg [=](a___b) <createTrigger> ["EmptyDetector", <getPos> <player>, <false>];
    _trg setTriggerArea [5, 5, 0, <false>];
    _trg <setTriggerActivation> ["CIV", "PRESENT", <true>];
    _trg <setTriggerStatements> ["this", "hint 'Civilian near player'", "hint 'no civilian near'"];

### Additional Information

See also:
:   [triggerArea](triggerArea "triggerArea") [createTrigger](createTrigger "createTrigger") [setTriggerActivation](setTriggerActivation "setTriggerActivation") [setTriggerStatements](setTriggerStatements "setTriggerStatements") [setTriggerText](setTriggerText "setTriggerText") [setTriggerTimeout](setTriggerTimeout "setTriggerTimeout") [setTriggerType](setTriggerType "setTriggerType") [inArea](inArea "inArea") [inAreaArray](inAreaArray "inAreaArray") [triggerInterval](triggerInterval "triggerInterval") [setTriggerInterval](setTriggerInterval "setTriggerInterval") [enableSimulation](enableSimulation "enableSimulation") [simulationEnabled](simulationEnabled "simulationEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTriggerArea&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setTriggerArea&oldid=364460>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Triggers](offline_stub "Category:Command Group: Triggers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")