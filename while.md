From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Repeats [Code](Code "Code") while the given condition is [true](true "true"). A part of while-[do](do "do") construct.

    ⚠

    * A while loop does not have any suspension, meaning that if used in [scheduled environment](Scheduler#Scheduled_Environment "Scheduler") without any suspension ([sleep](sleep "sleep") or [uiSleep](uiSleep "uiSleep")) the code will run multiple times per frame and consumes the 3 ms per frame scheduler execution limit. This should be avoided if not intended (see [Example 3](#Example_3)).
    * In [non-scheduled environment](Scheduler#Unscheduled_Environment "Scheduler"), while [do](do "do") loop is limited to 10,000 iterations, after which it exits even if condition is still [true](true "true").

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   while condition

Parameters:
:   condition: [Code](Code "Code")

Return Value:
:   [While Type](While_Type "While Type")

### Examples

Example 1:
:   while { a [<](a_less_b) b } <do> { a [=](a___b) a [+](_) 1 };

Example 2:
:   A practical example: Repair all members of a group to such a level that they are able to stand up:

    {
    <if> (<alive> [_x](Magic_Variables#x)) <then>
    {
    while { <not> <canStand> [_x](Magic_Variables#x) } <do>
    {
    [_x](Magic_Variables#x) <setDamage> (<damage> [_x](Magic_Variables#x) <-> 0.01);
    };
    };
    } <forEach> <units> <group> unitname;

Example 3:
:   0 <spawn> {
    // warning: while loop without suspension executes multiple times per frame
    <private> _counter [=](a___b) 0;
    <private> _endTime [=](a___b) <diag_tickTime> [+](_) 5;
    <private> _frameNo [=](a___b) <diag_frameNo>;
    while { <diag_tickTime> [<](a_less_b) _endTime } <do>
    {
    _counter [=](a___b) _counter [+](_) 1;
    };
    // in an empty mission, the _counter may go well over 2000 times per frame!
    <hint> <format> ["Average Execution: %1 times per frame", _counter [/](a___b) (<diag_frameNo> <-> _frameNo)];
    // with suspension
    <private> _counter [=](a___b) 0;
    <private> _endTime [=](a___b) <diag_tickTime> [+](_) 5;
    <private> _frameNo [=](a___b) <diag_frameNo>;
    while { <diag_tickTime> [<](a_less_b) _endTime } <do>
    {
    _counter [=](a___b) _counter [+](_) 1;
    <uiSleep> 0.001; // waits at least 1 frame
    };
    // _counter says one per frame, as expected
    <hint> <format> ["Average Execution: %1 times per frame", _counter [/](a___b) (<diag_frameNo> <-> _frameNo)];
    };

### Additional Information

See also:
:   [Control Structures](Control_Structures "Control Structures") [waitUntil](waitUntil "waitUntil") [for](for "for") [do](do "do")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=while&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on May 14, 2008 - 08:40 (UTC)
:   The boolean code that is used to evaluate the while condition can be preceded by code that executes a regular command.

    while { _a [=](a___b)_a [+](_) 1; _a [<](a_less_b) 10 } <do> { /* ... */ };

Retrieved from "<https://community.bistudio.com/wiki?title=while&oldid=369060>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")