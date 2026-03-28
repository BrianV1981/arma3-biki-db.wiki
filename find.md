From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") [1.99](offline_stub "Category:Introduced with Operation Flashpoint version 1.99")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Searches for an array element within an array or an ANSI string within an ANSI string.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    If Unicode support is desired, see [forceUnicode](forceUnicode "forceUnicode").

    ⚠

    Search is cASe-seNsItiVE!

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax 1

Syntax:
:   array find element

Parameters:
:   array: [Array](Array "Array") - array to search in
:   element: [Anything](Anything "Anything") - array element to find

Return Value:
:   [Number](Number "Number") - zero-based position of the first array element that matches x, -1 if not found

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.28") [1.28](offline_stub "Category:Introduced with Arma 3 version 1.28")

### Syntax 2

Syntax:
:   string find substring

Parameters:
:   string: [String](String "String") - string to search in
:   substring: [String](String "String") - substring to find

Return Value:
:   [Number](Number "Number") - zero-based position of the first sequence of characters that matches substring, -1 if not found

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Syntax 3

Syntax:
:   string find [substring, indexStart]

Parameters:
:   string: [String](String "String") - string to search in
:   substring: [String](String "String") - substring to find
:   indexStart: [Number](Number "Number") - zero-based index which defines where find starts from

Return Value:
:   [Number](Number "Number") - zero-based position of the first sequence of characters that matches substring, -1 if not found

### Examples

Example 1:
:   ["Apples", "Oranges", "Pears"] find "Oranges"; // returns 1

Example 2:
:   [1, [2], [[3]]] find [[3]]; // returns 2 - does not work in OFP, returns -1

Example 3:
:   <if> (<magazines> <player> find "Strela" [!=](a____b) -1) <then> { <hint> "You've got Strela!"; };

Example 4:
:   <hint> <str> ("japa is the man!" find "the man!"); // returns 8

Example 5:
:   "abc" find ""; // returns 0

Example 6:
:   "abcdefghijklmnopqrstuvxyz" find "z"; // returns 24
    "abcdefghijklmnopqrstuvxyz" find ["z", 20]; // returns 24, better performance

Example 7:
:   "abcßdef" find "c"; // 2
    "abcßdef" find "ß"; // 3
    "abcßdef" find "d"; // 5 - before forceUnicode
    <forceUnicode> 0; // since Arma 3 v2.02
    "abcßdef" find "d"; // 4

### Additional Information

See also:
:   [in](in "in") [findIf](findIf "findIf") [forceUnicode](forceUnicode "forceUnicode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=find&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Jan 04, 2015 - 09:38 (UTC)
:   Using **[nil](nil "nil")** on either side of **find** will make the whole statement return [Nothing](Nothing "Nothing"):

    _array [=](a___b) [1, 2, <nil>, 4, 5];
    _result [=](a___b) _array find <nil>;
    <hintSilent> <str> (<isNil> "_result"); // true
    _result [=](a___b) <nil> find 1;
    <hintSilent> <str> (<isNil> "_result"); // true

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jul 16, 2020 - 07:33 (UTC)
:   If you want to return all occurences of a given string in a string use the following code. Thanks to *sharp.* for providing the code.

    <private> _fnc_findStringsInString [=](a___b)
    {
    <params> ["_string", "_search"];
    <if> (_string [==](a____b) "") <exitWith> { [] };
    <private> _searchLength [=](a___b) <count> _search;
    <private> _return [=](a___b) [];
    <private> _i [=](a___b) 0;
    <private> _index [=](a___b) 0;
    <while> { _index [=](a___b) _string find _search; _index [!=](a____b) -1 } <do>
    {
    _string [=](a___b) _string <select> [_index [+](_) _searchLength];
    _i [=](a___b) _i [+](_) _index [+](_) _searchLength;
    _return <pushBack> _i <-> _searchLength;
    };
    _return;
    };
    ["Test,123,123,Test", "Test"] <call> _fnc_findStringsInString; // returns [0, 13]

Retrieved from "<https://community.bistudio.com/wiki?title=find&oldid=376413>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")