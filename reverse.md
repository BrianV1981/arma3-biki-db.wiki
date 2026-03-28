From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")

Hover & click on the images for description

### Description

Description:
:   Reverses given array by reference (modifies the original array, just like [resize](resize "resize")). The alternative syntax can be used to reverse a ANSI [string](String "String"). If Unicode support is desired, see [forceUnicode](forceUnicode "forceUnicode").

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   reverse array

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Alternative Syntax

Syntax:
:   reverse string

Parameters:
:   string: [String](String "String") - string to be reversed

Return Value:
:   [String](String "String") - reversed string

### Examples

Example 1:
:   _arr [=](a___b) [1,2,3];
    reverse _arr;
    <hint> <str> _arr; // [3,2,1]

Example 2:
:   _wordArr [=](a___b) <toArray> "gateman";
    reverse _wordArr;
    <hint> <toString> _wordArr; // nametag

Example 3:
:   reverse "treboR"; // Returns "Robert"

### Additional Information

See also:
:   [set](set "set") [resize](resize "resize") [select](select "select") [in](in "in") [find](find "find") [toArray](toArray "toArray") [toString](toString "toString") [forEach](forEach "forEach") [count](count "count") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [apply](apply "apply") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [arrayIntersect](arrayIntersect "arrayIntersect") [splitString](splitString "splitString") [joinString](joinString "joinString") [forceUnicode](forceUnicode "forceUnicode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=reverse&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=reverse&oldid=377138>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")