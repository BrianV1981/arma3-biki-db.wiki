From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   Splits the provided **ANSI** string into an array of tokens according to given delimiters.

    ⓘ

    For Unicode support, see [forceUnicode](forceUnicode "forceUnicode").

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   str splitString delimiters

Parameters:
:   str: [String](String "String") - the string to split
:   delimiters: [String](String "String") - one or more characters, each used as a separate delimiter; if empty, *str* is split by each character

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _str [=](a___b) "- This, is a sample string." splitString "-,. "; // ["This","is","a","sample","string"]
    _str <joinString> "#"; // "This#is#a#sample#string"

Example 2:
:   "\A3\ui_f\data\map\vehicleicons\iconLogic_ca.paa" splitString "\."; // ["A3","ui_f","data","map","vehicleicons","iconLogic_ca","paa"]

Example 3:
:   "1:2:3" splitString ":"; // ["1","2","3"]

Example 4:
:   "Japa is the best!" splitString "" <joinString> " "; // "J a p a i s t h e b e s t !"

Example 5:
:   _cmd [=](a___b) <currentMagazineDetail> <player>; // "9mm 16Rnd Mag(13/16)[id/cr:10000011/0]"
    _cmd splitString "([ ]/:)"; // ["9mm","16Rnd","Mag","13","16","id","cr","10000011","0"]

Example 7:
:   Remove all \r\n from file:

    <loadFile> "somefile.txt" splitString <toString> [13,10] <joinString> " ";

### Additional Information

See also:
:   [joinString](joinString "joinString") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [select](select "select") [in](in "in") [find](find "find") [toArray](toArray "toArray") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [arrayIntersect](arrayIntersect "arrayIntersect") [toString](toString "toString") [endl](endl "endl") [forceUnicode](forceUnicode "forceUnicode")[Unicode Character Table](http://www.utf8-chartable.de/) [strtok (C++)](http://www.cplusplus.com/reference/cstring/strtok/)

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=splitString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[BaerMitUmlaut](offline_stub "User:BaerMitUmlaut") - [c](offline_stub "Special:Contributions/BaerMitUmlaut")
:   Posted on May 17, 2016 - 14:18 (UTC)
:   This command is unreliable/broken when it comes to some non-ASCII characters (as of Arma 3 v1.58):

    "Mörser" splitString "" // -> ["M"," "," ","r","s","e","r"]
    "Mörser" splitString "ö" // -> ["M","rser"]
    "Mörser" splitString "ä" // -> ["M"," rser"]

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 17, 2016 - 14:03 (UTC)
:   This commands works only with ASCII chars, any chars with codes > 127, also used in different languages, will be converted to [" ", " "]. Use [toArray](toArray "toArray") to preserve special characters:

    _spaced [=](a___b) <toArray> "Mörser" <apply> {<toString> [[_x](Magic_Variables#x)]} <joinString> " "; // M ö r s e r

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jul 19, 2019 - 11:17 (UTC)
:   When working with string which contain linebreaks...

    "stringWith" [+](_) <endl> [+](_) "Linebreak" splitString ",; ";
    /*
    result is ["someStringWith
    Linebreak"]
    */

    ...one can remove those by adding [endl](endl "endl") as delimiter

    "stringWith" [+](_) <endl> [+](_) "Linebreak" splitString ",; " [+](_) <endl>; // result is ["someStringWith","Linebreak"]

Retrieved from "<https://community.bistudio.com/wiki?title=splitString&oldid=377128>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")