From Bohemia Interactive Community

(Redirected from [exitwith](index "exitwith"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Exits the **current** code scope. Often used for exiting [do](do "do"), [for](for "for"), [count](count "count"), [forEach](forEach "forEach") or the whole script.

    ⓘ

    See [Variables - Local Variables Scope](Variables#Local_Variables_Scope "Variables") for more information.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   ifType exitWith code

Parameters:
:   ifType: [If Type](If_Type "If Type")
:   code: [Code](Code "Code")

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   <systemChat> "start";
    <private> _condition [=](a___b) <true>;
    <if> (_condition) <then>
    {
    <if> (<true>) exitWith
    {
    <systemChat> "exiting if _condition scope";
    };
    <systemChat> "never shown";
    };
    <systemChat> "exiting #1 worked";
    <if> (<true>) exitWith
    {
    <systemChat> "exiting the main scope = leaving the whole script";
    };
    <systemChat> "never shown - the script has already ended";

Example 2:
:   <for> "_j" <from> 1 <to> 10 <do>
    {
    <systemChat> <format> ["%1", _j];
    // the for loop will cease and code execution will continue after the end of the loop
    <if> (_j [==](a____b) 5) exitWith
    {
    <systemChat> "5 is enough";
    };
    };
    <systemChat> "Complete";

Example 3:
:   Most loops will also terminate when their scope is exited. To exit and terminate scopes which are called every frame such as [onEachFrame](onEachFrame "onEachFrame") and [waitUntil](waitUntil "waitUntil") use the following examples:

    <onEachFrame> {
    <if> ([!](__a)<alive> <player>) exitWith
    {
    <onEachFrame> {};
    };
    };

    [_time](Magic_Variables#time) [=](a___b) <time> [+](_) 10;
    <waitUntil>
    {
    <if> (<time> [>](a_greater_b) [_time](Magic_Variables#time)) exitWith { <true> };
    <false>
    };

Example 4:
:   <while> { <true> } <do>
    {
    <if> (<alive> <player>) <then>
    {
    <if> (<time> [>](a_greater_b) 300) exitWith // [wrong] - it will only leave the "if alive player" scope, remaining in the "while true" loop forever
    {
    <hint> "exiting";
    };
    };
    };

Example 5:
:   <if> (_condition) exitWith
    {
    <hint> "reached";
    };
    // else { hint "not reached" }; // [wrong] - using else does not work and makes no sense here

    <if> (_condition) exitWith
    {
    <hint> "reached";
    };
    <hint> "not reached"; // [correct] - if _condition is met, the scope has already been exited by now

### Additional Information

See also:
:   [scopeName](scopeName "scopeName") [breakOut](breakOut "breakOut") [breakTo](breakTo "breakTo") [else](else "else") [Control Structures](Control_Structures "Control Structures") [then](then "then") [assert](assert "assert") [try](try "try") [catch](catch "catch") [throw](throw "throw")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=exitWith&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2010-05-28 - 22:15

[RoehrenRadio](offline_stub "User:RoehrenRadio")
:   Since Arma 2 uses Blocks in FSM as any ordinary Handle like [while](while "while"), [for](for "for") etc. in Scripts, **ExitWith** also only closes the Block in the FSM.

:   Posted on 2013-08-04 - 12:20

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   The command will exit the current scope - no ifs no buts. If the current scope is a loop, it will exit the loop. If the current scope is the main body of a script, it will exit the script. For more understanding of scopes and exitWith have a look at [this resource](http://killzonekid.com/arma-scripting-tutorials-scopes/).
:   Posted on 2016-03-10 - 08:31 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   exitWith cannot be used in event handlers with override ability to simply exit with override value. The following is incorrect:

    // INCORRECT USAGE
    <onMapSingleClick> { <if> ([!](__a)<isServer>) exitWith { <true> } };

    The override value must be returned in the main scope of EH, but since it is exited with exitWith, it never happens. The correct way in this case would be:

    // CORRECT USAGE
    <onMapSingleClick> { <call> { <if> ([!](__a)<isServer>) exitWith { <true> } } };

    exitWith will exit current [call](call "call") scope only and override value therefore will appear in the main scope of the EH, right where we want it.

Retrieved from "<https://community.bistudio.com/wiki?title=exitWith&oldid=369326>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")