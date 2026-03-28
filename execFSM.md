From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Execute scripted [FSM](FSM "FSM") and return the FSM handle or 0 when failed. The FSM file is first searched in the mission folder, then in the campaign scripts folder and finally in the global scripts folder. Argument (if any) are available in _this variable inside FSM. Variables set inside FSMs can be read/modified externally, using [setFSMVariable](setFSMVariable "setFSMVariable") and [getFSMVariable](getFSMVariable "getFSMVariable") commands.  
      
    The return value is the FSM handle; it can be used to determine (via [completedFSM](completedFSM "completedFSM")) when the FSM has finished.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In Arma 3, the FSM handle is also available within the FSM through the _thisFSM variable.

    Scripted FSMs are added into the scheduler just like [exec](exec "exec") scripts, [execVM](execVM "execVM") scripts and [spawn](spawn "spawn") scripts.  
    To see what FSMs are currently in the scheduler, use [diag_activeMissionFSMs](diag_activeMissionFSMs "diag activeMissionFSMs") command.

    ⚠

    While the code placed into any of the sections of FSM cannot be suspended ([canSuspend](canSuspend "canSuspend") is false), the FSM itself is suspended every simulation between the state's init and precondition (exception is the **init state**). This is the only place where scripted FSM is suspended/resumed.
    The usual difference between the state's init and precondition is 1 frame but if the scheduler is busy it can take longer. See [FSM](FSM "FSM") for more information about FSM's structure.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax 1

Syntax:
:   arguments execFSM fsmFilePath

Parameters:
:   arguments: [Anything](Anything "Anything") - arguments accessible as _this in the FSM
:   fsmFilePath: [String](String "String") - file with FSM code

Return Value:
:   [Number](Number "Number") - FSM handle (also available as _thisFSM in the FSM)

### Syntax 2

Syntax:
:   execFSM fsmFilePath

Parameters:
:   fsmFilePath: [String](String "String") - file with FSM code

Return Value:
:   [Number](Number "Number") - FSM handle (also available as _thisFSM in the FSM)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   arguments execFSM [fsmFilePath, allowTermination]

Parameters:
:   arguments: [Anything](Anything "Anything") - arguments accessible as _this in the FSM
:   fsmFilePath: [String](String "String") - file with FSM code
:   allowTermination: [Boolean](Boolean "Boolean") - [true](true "true") to allow FSM termination with [terminate](terminate "terminate") command. Optional, default [false](false "false")

Return Value:
:   [Number](Number "Number") - FSM handle (also available as _thisFSM in the FSM)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 4

Syntax:
:   execFSM [fsmFilePath, allowTermination]

Parameters:
:   fsmFilePath: [String](String "String") - file with FSM code
:   allowTermination: [Boolean](Boolean "Boolean") - [true](true "true") to allow FSM termination with [terminate](terminate "terminate") command. Optional, default [false](false "false")

Return Value:
:   [Number](Number "Number") - FSM handle (also available as _thisFSM in the FSM)

### Examples

Example 1:
:   _id [=](a___b) <player> execFSM "test.fsm";

Example 2:
:   _handle [=](a___b) [_a, _b, _c] execFSM "test.fsm";

Example 3:
:   _handle [=](a___b) execFSM "test.fsm";

### Additional Information

See also:
:   [FSM](FSM "FSM") [FSM Editor Manual](FSM_Editor_Manual "FSM Editor Manual") [execVM](execVM "execVM") [call](call "call") [spawn](spawn "spawn") [exec](exec "exec") [commandFSM](commandFSM "commandFSM") [completedFSM](completedFSM "completedFSM") [doFSM](doFSM "doFSM") [getFSMVariable](getFSMVariable "getFSMVariable") [setFSMVariable](setFSMVariable "setFSMVariable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=execFSM&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=execFSM&oldid=363581>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")