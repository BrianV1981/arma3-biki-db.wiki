From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   List of the commands that work with forceUnicode

    * [copyFromClipboard](copyFromClipboard "copyFromClipboard")
    * [copyToClipboard](copyToClipboard "copyToClipboard")
    * [count](count "count")
    * [find](find "find")
    * [in](in "in")
    * [insert](insert "insert")
    * [reverse](reverse "reverse")
    * [select](select "select")
    * [splitString](splitString "splitString")
    * [trim](trim "trim")
    * [regexFind](regexFind "regexFind")
    * [regexMatch](regexMatch "regexMatch")
    * [regexReplace](regexReplace "regexReplace")

    Sets the Unicode flag which forces some of the string manipulation commands to switch to [Unicode](https://en.wikipedia.org/wiki/Unicode).
    The Unicode flag is always set right after forceUnicode command execution, but is reset depending on the command mode (see *[mode](#Syntax_1)*).

    When the flag is set it will also affect all scopes within the script including child scopes (see [diag_scope](diag_scope "diag scope")).

    There are many other string manipulation commands like [ctrlSetText](ctrlSetText "ctrlSetText"), [getTextWidth](getTextWidth "getTextWidth"), etc. that support Unicode by design so no additional forcing is needed.

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   forceUnicode mode

Parameters:
:   mode: [Number](Number "Number") - mode of operation, can be:

    * -1 - resets previously set Unicode flag
    * 0 - sets Unicode flag until the end of script
    * 1 - sets Unicode flag until after next supported command or until the end of script, whichever comes earlier

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   <copyToClipboard> "д"; // copies "Ð´" to clipboard
    forceUnicode 1;
    <copyToClipboard> "д"; // copies "д" to clipboard

Example 2:
:   <private> _string [=](a___b) "привет"; // a string that uses Unicode characters
    <systemChat> <str> <count> _string; // 12 - the character count is wrong without forceUnicode
    <call> {
    <systemChat> <str> <count> _string; // 12 - identical result
    forceUnicode 0;
    <systemChat> <str> <count> _string; // 6 - correct result
    };
    <systemChat> <str> <count> _string; // 6 - outer scope is affected by forceUnicode as well, because the command mode is 0
    forceUnicode -1; // cancelled
    <call> {
    <systemChat> <str> <count> _string; // 12 - wrong count
    forceUnicode 1;
    <systemChat> <str> <count> _string; // 6 - correct result, but Unicode it reset after this operation, because command mode is 1
    };
    <systemChat> <str> <count> _string; // 12 - outer scope is not affected as it was reset right after count

### Additional Information

See also:
:   [copyToClipboard](copyToClipboard "copyToClipboard") [copyFromClipboard](copyFromClipboard "copyFromClipboard") [select](select "select") [count](count "count") [in](in "in") [insert](insert "insert") [find](find "find") [splitString](splitString "splitString") [reverse](reverse "reverse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forceUnicode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=forceUnicode&oldid=377708>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")