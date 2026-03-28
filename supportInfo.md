From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates a list of supported operators and type. Each field of array has the format: "x:name" Where x can be:

    * 't' - type
    * 'n' - [nullar](SQF_Syntax#Nular_Operators "SQF Syntax") operator
    * 'u' - [unary](SQF_Syntax#Unary_Operators "SQF Syntax") operator
    * 'b' - [binary](SQF_Syntax#Binary_Operators "SQF Syntax") operator.

    'name' is the operator or type name (in case operator, type of input operands is included).
    *mask* parameter can be an empty string, or one of field. In this case, function returns empty array, if operator is not included in the list. Limited wildcard support is available. Type *x* may be replaced with ***, meaning all types. For the *mask* partial match may be used, like *abc**, meaning any operators starting with 'abc' are reported, for example:

    * "" - list all types and commands
    * "t:*" - list all types
    * "*:<command>*" - list all entries for script *<command>*
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") "i:<command>" - extended information about script *<command>*, [Array](Array "Array") of [Array](Array "Array") of [Strings](String "String") in format:  
      [type, lowerCaseName, camelCaseName, description, example, result, resultType, leftArgType, rightArgType, [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") syntax]

    ⓘ

    "i:*" is not a wildcard but returns information about the [multiplication operator](a___b "a * b") instead.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   supportInfo mask

Parameters:
:   mask: [String](String "String")

Return Value:
:   [Array](Array "Array") - array with requested info or empty array []

### Examples

Example 1:
:   supportInfo "b:select*"; // returns ["b:ARRAY select SCALAR","b:ARRAY select BOOL","b:CONFIG select SCALAR"]

Example 2:
:   Return all available commands:

    _commands [=](a___b) supportInfo "";

### Additional Information

See also:
:   [productVersion](productVersion "productVersion") [requiredVersion](requiredVersion "requiredVersion")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=supportInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 24, 2014 - 19:27 (UTC)
:   To get the list of all supported commands in Arma 3 one can simply:

    { <diag_log> [_x](Magic_Variables#x) } <forEach> supportInfo "";

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Oct 19, 2020 - 10:23 (UTC)
:   Since you can't use supportInfo "i:*" as a wildcard to get a list of all commands with detailed information, use this code instead:

    _allCommands [=](a___b) [];
    supportInfo "" <apply> {
    [_x](Magic_Variables#x) <splitString> ":" <params> ["_t", "_x"];
    <if> (_t [!=](a____b) "t") <then> {
    [_x](Magic_Variables#x) [=](a___b) [_x](Magic_Variables#x) <splitString> " ";
    _command [=](a___b) <switch> <count> [_x](Magic_Variables#x) <do> {
    <case> 1;
    <case> 2[:](a___b) { [_x](Magic_Variables#x) [#](a_hash_b) 0 };
    <case> 3[:](a___b) { [_x](Magic_Variables#x) [#](a_hash_b) 1 };
    <default> {<nil>};
    };
    _allCommands <pushBackUnique> _command;
    };
    };
    _allCommands <sort> <true>;
    _allCommands [=](a___b) _allCommands <apply> {
    supportInfo <format>["i:%1", [_x](Magic_Variables#x)]
    };
    _allCommands;

Retrieved from "<https://community.bistudio.com/wiki?title=supportInfo&oldid=353306>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")