From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Compiles and adds an [SQF](SQF_Syntax "SQF Syntax") [script](Script_Handle "Script Handle") to the [scheduler](Scheduler "Scheduler") queue and returns script handle (see also [Example 4](#Example_4)).
    The script does not execute immediately upon running execVM command but with some delay depending on the VM's scripts queue and engine load.

    ⓘ

    * If the same script is to be executed more than one time, declaring it as a [Function](Arma_3__Functions_Library "Arma 3: Functions Library") is recommended to avoid recompiling and wasting performance with every execution.
    * The script is searched for in the following directories in that order:
      + mission directory
      + campaign scripts directory
      + global scripts directory.
    * To see what VM scripts are currently in the scheduler, use [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts") command.

    ⚠

    * The .sqf file extension is not mandatory but is strongly recommended as using non-standard extensions may cause problems during binarisation
    * If the script file is not prepared using UTF-8 encoding and contains some characters [with codes](toArray "toArray") > 127, they might convert incorrectly.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   arguments execVM filename

Parameters:
:   arguments: [Anything](Anything "Anything") - arguments accessible as [_this](Magic_Variables#this "Magic Variables") in the script
:   filename: [String](String "String") - path to the [SQF](SQF_Syntax "SQF Syntax") script file

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

### Alternative Syntax

Syntax:
:   execVM filename

Parameters:
:   filename: [String](String "String") - path to the [SQF](SQF_Syntax "SQF Syntax") script file

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

### Examples

Example 1:
:   execVM "test.sqf";

Example 2:
:   _handle [=](a___b) <player> execVM "test.sqf";
    <waitUntil> { <scriptDone> _handle };

    The following is also possible in Arma 3:

    <private> _handle [=](a___b) execVM "123.sqf";
    <waitUntil> { <isNull> _handle };

Example 3:
:   [<player>, 0.75] execVM "setDamage.sqf";

    setDamage.sqf:

    <params> ["_unit", "_damage"];
    _unit <setDamage> _damage;

Example 4:
:   execVM equivalence:

    <private> _handle [=](a___b) _args execVM "someFile.sqf";
    // is practically identical to
    <private> _handle [=](a___b) _args <spawn> <compile> <preprocessFileLineNumbers> "someFile.sqf";

### Additional Information

See also:
:   [call](call "call") [spawn](spawn "spawn") [exec](exec "exec") [execFSM](execFSM "execFSM") [scriptDone](scriptDone "scriptDone") [scriptNull](scriptNull "scriptNull") [terminate](terminate "terminate") [sleep](sleep "sleep") [uiSleep](uiSleep "uiSleep") [waitUntil](waitUntil "waitUntil") [canSuspend](canSuspend "canSuspend") [diag_activeScripts](diag_activeScripts "diag activeScripts") [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts") [SQF Syntax](SQF_Syntax "SQF Syntax") [Control Structures](Control_Structures "Control Structures")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=execVM&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=execVM&oldid=336954>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")