From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   Joins *array* into [String](String "String") with provided *separator*. Array can be of mixed types, all elements will be converted to [String](String "String") prior to joining, but the fastest operation is on the array of [Strings](String "String").

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   array joinString separator

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   separator: [String](String "String") - separator used to join array elements.

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   _str [=](a___b) "- This, is a sample string." <splitString> "-,. "; // ["This","is","a","sample","string"]
    _str joinString " "; // "This is a sample string"

Example 2:
:   ["This","is","sparta"] joinString " ~ "; // "This ~ is ~ sparta"

Example 3:
:   ["1",2,<text> "3"] joinString ""; // "123"

Example 4:
:   "Japa is the best!" <splitString> "" joinString " "; // "J a p a i s t h e b e s t !"

Example 5:
:   Remove all \r\n from file:

    <loadFile> "somefile.txt" <splitString> <toString> [13,10] joinString " "

### Additional Information

See also:
:   [splitString](splitString "splitString") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [select](select "select") [in](in "in") [find](find "find") [toArray](toArray "toArray") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [arrayIntersect](arrayIntersect "arrayIntersect") [toString](toString "toString") [endl](endl "endl")[Unicode Character Table](http://www.utf8-chartable.de/)

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=joinString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=joinString&oldid=377091>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")