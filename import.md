From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Imports one or multiple local variables from the parent scope, and defines them as [private](private "private") variables in the current scope. It can bypass [privateAll](privateAll "privateAll").

    ⓘ

    For the config keyword, see [import (Config)](import__Config_ "import (Config)").

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   import variableName

Parameters:
:   variableName: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - variable(s) to import

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _myVar [=](a___b) 1;
    <call>
    {
    import "_myVar"; // similar to: private _myVar = _myVar;
    };

Example 2:
:   <private> _a [=](a___b) 1;
    <private> _b [=](a___b) 2;
    <call>
    {
    import ["_a", "_b"]; // similar to: [_a, _b] params ["_a", "_b"];
    };

### Additional Information

See also:
:   [privateAll](privateAll "privateAll") [private](private "private") [params](params "params")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=import&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Mar 03, 2024 - 18:31 (UTC)
:   When making local functions, the imported variable does not have to exist until the function is called.

    // Local function
    <private> _stringifyNum [=](a___b) {
    import "_num";
    <str> _num;
    };
    <private> _num [=](a___b) 5;
    <call> _stringifyNum;
    // Returns "5"

Retrieved from "<https://community.bistudio.com/wiki?title=import&oldid=369760>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")