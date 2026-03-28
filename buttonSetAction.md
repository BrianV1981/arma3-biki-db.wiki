From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   🕖

    This information is **obsolete**. Reason: Use [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") instead.

    Set the action of a control of the currently active user dialog. The script statement is executed on button release and _this is available, but contains ""; See [Arma: GUI Configuration](Arma__GUI_Configuration "Arma: GUI Configuration") for more information about user dialogs. Works with:

    * [CT_BUTTON](CT_BUTTON "CT BUTTON")
    * [CT_XBUTTON](CT_XBUTTON "CT XBUTTON")
    * [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT")
    * [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON")

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   buttonSetAction [idc, action]

Parameters:
:   idc: [Number](Number "Number") - button IDC
:   action: [String](String "String") - **[SQS](SQS_Syntax "SQS Syntax")** code body that should be executed when the button/active text is clicked

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control buttonSetAction action

Parameters:
:   control: [Control](Control "Control") - button control
:   action: [String](String "String") - **[SQS](SQS_Syntax "SQS Syntax")** code body that should be executed when the button/active text is clicked

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   buttonSetAction [100, "player exec ""reply.sqs"""];

Example 2:
:   _ctrl buttonSetAction "if (alive bob) then {hint 'alive'} else {hint 'dead'}"; // SQF but SQS compatible, see SQS

Example 3:
:   Script is [SQS](SQS_Syntax "SQS Syntax"):

    _control buttonSetAction "hint format ['Is SQS: %1', !isNil '_time']"

### Additional Information

See also:
:   [buttonAction](buttonAction "buttonAction")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=buttonSetAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kungtotte](offline_stub "User:Kungtotte (page does not exist)") - [c](offline_stub "Special:Contributions/Kungtotte")
:   Posted on Oct 05, 2009 - 16:23 (UTC)
:   When using buttonSetAction for an ActiveText control from a script, you cannot use any variables local to the script in it.

    /* This will print 'any bar' in the hint box,
    since _foo has no value according to buttonSetAction */
    _foo [=](a___b) "foo";
    buttonSetAction [100, "hint format [""%1 bar"", _foo];"];

[Molaron](offline_stub "User:Molaron (page does not exist)") - [c](offline_stub "Special:Contributions/Molaron")
:   Posted on Feb 15, 2016 - 10:15 (UTC)
:   This command does not overwrite the button's action that was set via "action" in the .hpp of the dialog.

[Nomisum](offline_stub "User:Nomisum") - [c](offline_stub "Special:Contributions/Nomisum")
:   Posted on Jun 11, 2016 - 19:24 (UTC)
:   To use variables local to the defining script, a syntax like the one below needs to be used:

    _foo [=](a___b) "foo";
    buttonSetAction [100, <format> ["hint '%1 bar'", _foo]];

    works! thanks to [Kronzky](offline_stub "User:Kronzky") for commenting this workaround in the VBS wiki

Retrieved from "<https://community.bistudio.com/wiki?title=buttonSetAction&oldid=364179>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")