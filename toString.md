From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts the supplied [Array](Array "Array") of [Numbers](Number "Number") into a [String](String "String") through [Unicode](https://en.wikipedia.org/wiki/Unicode) characters representation conversion, or provided [Code](Code "Code") to [compilable](compile "compile") [String](String "String").

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   toString array

Parameters:
:   array: [Array](Array "Array") of [Numbers](Number "Number")

    ⚠

    If *array* contains non-number values, the following error might appear in .rpt file: Bad conversion: scalar. See [parseSimpleArray](parseSimpleArray "parseSimpleArray") for multi-type array.

Return Value:
:   [String](String "String") - [Unicode](https://en.wikipedia.org/wiki/Unicode) numbers converted to [String](String "String") of characters

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Alternative Syntax

Syntax:
:   toString code

Parameters:
:   code: [Code](Code "Code")

Return Value:
:   [String](String "String") - [compilable](compile "compile") [String](String "String") from provided code

### Examples

Example 1:
:   <hint> toString [65,97,338]; // returns "AaŒ"

Example 2:
:   ["test", "test"] <joinString> toString [12345] <splitString> toString [12345]; // ["test", "test"]

Example 3:
:   <private> _compilableString [=](a___b) toString { <hint> "it works!" };
    <hint> _compilableString; // hints ' hint "it works!" '
    <sleep> 2;
    <call> <compile> _compilableString; // hints ' it works! '

### Additional Information

See also:
:   [parseSimpleArray](parseSimpleArray "parseSimpleArray") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [select](select "select") [in](in "in") [find](find "find") [toArray](toArray "toArray") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [arrayIntersect](arrayIntersect "arrayIntersect") [splitString](splitString "splitString") [joinString](joinString "joinString") [toLower](toLower "toLower") [toUpper](toUpper "toUpper") [toFixed](toFixed "toFixed") [endl](endl "endl") [format](format "format") [formatText](formatText "formatText") [toLowerANSI](toLowerANSI "toLowerANSI") [toUpperANSI](toUpperANSI "toUpperANSI")[Unicode Character Table](http://www.utf8-chartable.de/)

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=toString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Feb 10, 2015 - 21:05 (UTC)
:   Tabs and new lines can be created with toString [9] and toString [10], respectively. Alternatively, a new line can also be created with toString [92,110] ("\n"). If you save these strings into a variable, they can be manipulated like any other string. For example, the following code will work just fine and return the expected output:

    _tab [=](a___b) toString [9];
    <for> "_i" <from> 0 <to> 3 <do>
    {
    _tab [=](a___b) _tab [+](_) (toString [9]);
    };
    <copyToClipboard> <format> ["x%1x",tab];

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 25, 2015 - 09:58 (UTC)
:   While you can convert any [String](String "String") to [Array](Array "Array") with [toArray](toArray "toArray") command, only numbers from 1 to 55295 (not 65535 as expected) can be successfully converted to [String](String "String") with toString and then back to [Array](Array "Array") with [toArray](toArray "toArray") without loss of data.

Retrieved from "<https://community.bistudio.com/wiki?title=toString&oldid=351525>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")