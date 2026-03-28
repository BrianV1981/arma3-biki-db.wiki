From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   Creates a string containing a line break, similar to [lineBreak](lineBreak "lineBreak") for [text](text "text"). The name is inspired by c++ std::endl (**end** **l**ine).
    The command returns "\r\n", which contains control characters rather than printable characters:

    <hint> <str> <count> "\r\n"; // 4
    <hint> <str> <count> endl; // 2

    The line break works for [diag_log](diag_log "diag log") and [ctrlSetText](ctrlSetText "ctrlSetText").
    It does not work with the [hint](hint "hint") because [hint](hint "hint") interprets printable "\n" as line break instead.
    Alternatively one can use [toString](toString "toString") command to get other characters.

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   endl

Return Value:
:   [String](String "String") - line break

### Examples

Example 1:
:   <diag_log> ("line1" [+](_) endl [+](_) "line2");

Example 2:
:   _ctrl [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscTextMulti", -1];
    _ctrl <ctrlSetPosition> [0,0,1,1];
    _ctrl <ctrlCommit> 0;
    _ctrl <ctrlSetText> <format> ["line1%1line2%1line3", endl];

### Additional Information

See also:
:   [lineBreak](lineBreak "lineBreak") [str](str "str") [format](format "format") [toString](toString "toString") [joinString](joinString "joinString") [splitString](splitString "splitString") [toArray](toArray "toArray")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=endl&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Jul 15, 2020 - 11:50 (UTC)
:   <toArray> endl results in [13, 10]. <toString> [13, 10] is therefore equivalent (or at least very similar) to endl.

Retrieved from "<https://community.bistudio.com/wiki?title=endl&oldid=325316>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")