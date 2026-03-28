From Bohemia Interactive Community

(Redirected from [toLowerAnsi](index "toLowerAnsi"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/e/ea/ISO-8859-1.jpg/300px-ISO-8859-1.jpg)](offline_stub)

    ISO-8859-1

    Converts the supplied string to all lower case characters fast (could be 3× faster than [toLower](toLower "toLower")).
    [ANSI](https://stackoverflow.com/questions/701882/what-is-ansi-format/701920) in this case refers to [ISO-8859-1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1) code page.
    The command is primary designed to convert characters with  [codes](toArray "toArray") 0...127 however it will also convert other characters in 128...255 range as long as they are present in ISO-8859-1 codepage.

    For Unicode alternative see [toLower](toLower "toLower").

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   toLowerANSI string

Parameters:
:   string: [String](String "String") - string to convert

Return Value:
:   [String](String "String") - all lower case string

### Examples

Example 1:
:   <hint> toLowerANSI "AaBb1"; // returns "aabb1"

### Additional Information

See also:
:   [toUpperANSI](toUpperANSI "toUpperANSI") [toLower](toLower "toLower") [toString](toString "toString") [toArray](toArray "toArray") [toUpper](toUpper "toUpper") [toFixed](toFixed "toFixed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=toLowerANSI&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=toLowerANSI&oldid=339603>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")