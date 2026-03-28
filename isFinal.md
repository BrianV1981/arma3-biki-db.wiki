From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Checks if [Code](Code "Code") or a variable was compiled final with [compileFinal](compileFinal "compileFinal").

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   isFinal variable

Parameters:
:   variable: [Code](Code "Code"), [String](String "String"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Array](Array "Array") or [HashMap](HashMap "HashMap")

    * [Code](Code "Code")
    * [String](String "String") - the name of the variable holding [Code](Code "Code")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Array](Array "Array") - an array that is a [HashMapKey](HashMapKey "HashMapKey"), a trigger's [thisList](Magic_Variables#thisList) array, made final with [compileFinal](compileFinal "compileFinal") etc.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [HashMap](HashMap "HashMap") - a hashmap made final with [compileFinal](compileFinal "compileFinal")

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if final, [false](false "false") if not

### Examples

Example 1:
:   <private> _myCode [=](a___b) <compileFinal> "a = a + 1";
    <systemChat> <format> ["isFinal ""_myCode"": %1", isFinal "_myCode"]; // true
    <systemChat> <format> ["isFinal _myCode: %1", isFinal _myCode]; // true
    <systemChat> <format> ["isFinal some code: %1", isFinal { <hint> "Hello there" }]; // false
    <private> _myArray1 [=](a___b) <list> _myTrigger;
    <systemChat> <format> ["isFinal _myArray1: %1", isFinal _myArray1]; // true
    <private> _myArray2 [=](a___b) [1, 2, 3];
    <systemChat> <format> ["isFinal _myArray2: %1", isFinal _myArray2]; // false
    <private> _myHashMap [=](a___b) <compileFinal> <createHashMap>;
    <systemChat> <format> ["isFinal _myHashMap: %1", isFinal _myHashMap]; // true

Example 2:
:   Avoid .rpt's overwrite warnings:

    <if> ([!](__a)isFinal fnc_myCode) <then> { fnc_myCode [=](a___b) <compileFinal> str_myCode };

### Additional Information

See also:
:   [compile](compile "compile") [compileFinal](compileFinal "compileFinal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isFinal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isFinal&oldid=351275>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")