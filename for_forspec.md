From Bohemia Interactive Community

(Redirected from [for forspec](index "for forspec"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   This operator creates a [For Type](For_Type "For Type") which is used in the for-constructs.

    ⚠

    The alternative syntax for _array <do> _code is [slower](Code_Optimisation#for "Code Optimisation") than the first syntax because the condition is checked in every iteration, and it has a few bugs.  
    It is only kept for backward compatibility; always use the first syntax for "_i" <from> 0 <to> _end <do> _code.

Problems:
:   [![Arma 2](/wikidata/images/thumb/9/97/Logo_A2.png/48px-Logo_A2.png)](offline_stub "Arma 2")

    There is an [Arma 2](offline_stub "Category:Arma 2") issue (not present in Arma 2:OA nor in Arma 3) where having a capital letter in the variable name **will** throw an error:

    for "_i" <from> 0 <to> 2 <do> { <hintSilent> <str> _i; }; // works
    for "_I" <from> 0 <to> 2 <do> { <hintSilent> <str> _I; }; // "variable _i is not defined" error

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   for arguments

Parameters:
:   arguments: [String](String "String") - declares the index variable name like "_myVar". [from](from "from") and [to](to "to") are required, [step](step "step") is optional.

Return Value:
:   [For Type](For_Type "For Type")

### Alternative Syntax

Syntax:
:   for [init, condition, codeToExecute]

Parameters:
:   init: [Code](Code "Code") - loop variable definition
:   condition: [Code](Code "Code") - [called](call "call") code returns [false](false "false"), leave the for-loop
:   codeToExecute: [Code](Code "Code") - code to be run on each loop

Return Value:
:   [For Type](For_Type "For Type")

### Examples

Example 1:
:   // will output 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 (the to value being inclusive)
    for "_i" <from> 1 <to> 10 <do> { <systemChat> <str> _i; };

Example 2:
:   // will output 9, 7, 5, 3, 1
    for "_i" <from> 9 <to> 1 <step> -2 <do> { <systemChat> <str> _i; };

Example 3:
:   // will output 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
    for [{ _i [=](a___b) 0 }, { _i [<](a_less_b) 10 }, { _i [=](a___b) _i [+](_) 1 }] <do> { <systemChat> <str> _i };

Example 4:
:   // BAD CODE
    _i [=](a___b) 100;
    for [{ _i [=](a___b) 0 }, { _i [<](a_less_b) 5 }, { _i [=](a___b) _i [+](_) 1 }] <do> { /* code */ };
    <hint> <str> _i; // 5
    // GOOD CODE (private keyword is recommended)
    _i [=](a___b) 100;
    for [{ <private> _i [=](a___b) 0 }, { _i [<](a_less_b) 5 }, { _i [=](a___b) _i [+](_) 1 }] <do> { /* code */ };
    <hint> <str> _i; // 100
    // BEST CODE (primary syntax, fastest)
    _i [=](a___b) 100;
    for "_i" <from> 0 <to> 4 <do> { /* code */ };
    <hint> <str> _i; // 100

### Additional Information

See also:
:   [Control Structures](Control_Structures "Control Structures") [while](while "while") [do](do "do")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=for&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Alef](offline_stub "User:Alef") - [c](offline_stub "Special:Contributions/Alef")
:   Posted on Apr 29, 2010 - 16:06 (UTC)
:   for "_i" <from> 0 <to> 0 <do> {}; // will do once, with _i = 0
    for "_i" <from> 0 <to> -1 <do> {}; // will not do

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 15, 2014 - 12:54 (UTC)
:   * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16") Please note the difference between the two syntaxes; for *arguments* detects Boolean in each scope while for *array* doesn’t. e.g.

    | command | Structure | Summary |
    | --- | --- | --- |
    | for *array* | a [=](a___b) 0; b [=](a___b) <true>; for [{ _i [=](a___b) 0 }, { _i [<](a_less_b) 10 [&&](a____b) b }, { _i [=](a___b) _i [+](_) 1 }] <do> { a [=](a___b) a [+](_) 1; <if> (a [>=](a_greater__b) 7) <then> {b [=](a___b) <false>} }; | loop can be exited via [Boolean](Boolean "Boolean") control, possible workaround can be e.g [BIS_fnc_areEqual](BIS_fnc_areEqual "BIS fnc areEqual") |
    | for *arguments* | a [=](a___b) 0; for "_i" <from> 0 <to> 10 <do> { a [=](a___b) a [+](_) 1; <if> (a [>=](a_greater__b) 7) exitwith {}; }; | has to be exited via [exitWith](exitWith "exitWith") |

    * Never try to tell a decimal number via binary number in a loop; otherwise the loop will be infinite:

    for [{_a [=](a___b) 0},{_a [!=](a____b) 1},{_a [=](a___b) _a [+](_) 0.1}] <do> {}; // an infinite loop; _a will never be 1 so the scope will always be true

    Any binary number behind the decimal point is always the sum of 1/2, 1/4, 1/8, 1/16 etc. so decimal number with odd denominator like 1/3 or 1/10 cannot be exactly equal to each other.

    * Avoid too large factorial multiply which may loose the leading indicator in result. And 12 is the biggest accessable factor in this example.

    for [{_a [=](a___b) 2; _b [=](a___b) 1;},{_a [<](a_less_b) 100},{_a [=](a___b) _a [+](_) 1}] <do> {_b [=](a___b) _b [*](a___b) _a}; // _b = 1.#INF

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 04, 2015 - 19:27 (UTC)
:   Variable name doesn't have to start with _. could be:

    for "LAlala" <from> 0 <to> 0 <do> { <hint> <str> LAlala }; // 0

    The variable *LAlala* will exist only inside [do](do "do") {} scope and will not overwrite any variable of the same name that existed before.

[Nickorr](offline_stub "User:Nickorr (page does not exist)") - [c](offline_stub "Special:Contributions/Nickorr")
:   Posted on Jun 04, 2015 - 19:45 (UTC)
:   Dont use this notation if you plan to change the cycle ranges dynamically. The range values are checked only before the cycle started. Use for *array* instead.   
    Example, that won't work correctly:

    _xy [=](a___b) [1,2,3,4,5,6,7,8,9,10];
    for "_i" <from> 0 <to> (<count> _xy <-> 1) <do>
    {
    <if> ( _xy <select> _i [==](a____b) 3 ) <then>
    {
    _xy <deleteAt> _i;
    _i [=](a___b) _i <-> 1;
    };
    };

    (Here the _i = 9 step will still be checked by the cycle, which will lead to "out of the array range" error.)   
    This code will work correctly:

    _xy [=](a___b) [1,2,3,4,5,6,7,8,9,10];
    for [{_i [=](a___b) 1},{_i[<=](a_less__b)(<count> _xy <-> 1)},{_i[=](a___b)_i[+](_)1}] <do>
    {
    <if> ( _xy <select> _i [==](a____b) 3 ) <then>
    {
    _xy <deleteAt> _i;
    _i [=](a___b) _i <-> 1;
    };
    };

    (The last step here will be _i = 8 with array looking like this: [1,2,4,5,6,7,8,9,10])

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Jan 29, 2016 - 05:18 (UTC)
:   For loops can be safely nested. This means that there should not be any problems with recursion.

    _array [=](a___b) [];
    for "_i" <from> 0 <to> 3 <do>
    {
    for "_i" <from> 0 <to> 3 <do>
    {
    _array <pushBack> _i;
    };
    _array <pushBack> _i;
    };
    <hint> <str> _array;

Retrieved from "<https://community.bistudio.com/wiki?title=for&oldid=353544>"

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