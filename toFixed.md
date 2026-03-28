From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")

Hover & click on the images for description

### Description

Description:
:   Converts a number into a string, keeping the specified number of decimals. If the desired number of decimals is higher than the actual number, nulls are added to create the desired decimal length. This command is almost identical in behaviour to JavaScript [toFixed()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)  
      
    The alternative syntax acts as keyword and switches engine's [Number](Number "Number") to [String](String "String") global conversion into desired format, from the moment it is applied until the end of script.
    To reset output back to default at any time, use toFixed -1 - see [Example 5](#Example_5).

    ⓘ

    Converted number is never presented in scientific notation unlike with other number to string commands. Also Arma's default string conversion limits numbers to 6 [significant figures](https://en.wikipedia.org/wiki/Significant_figures), whereas with this command it is possible to preserve some extra precision - see [Example 6](#Example_6).

Groups:
:   [Math](offline_stub "Category:Command Group: Math")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   number toFixed decimals

Parameters:
:   number: [Number](Number "Number") - number to convert
:   decimals: [Number](Number "Number") - number of decimals to display (range 0-20)

Return Value:
:   [String](String "String")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

### Alternative Syntax

Syntax:
:   toFixed decimals

Parameters:
:   decimals: [Number](Number "Number") - number of decimals to display (range 0-20). -1 to reset to default number of decimals

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   123 toFixed 2; // "123.00"

Example 2:
:   2.34 toFixed 1; // "2.3"
    2.35 toFixed 1; // "2.4"

Example 3:
:   Convert position to string preserving position precision:

    fn_posToString [=](a___b)
    {
    <format> [
    "[%1,%2,%3]",
    [_this](Magic_Variables#this) <select> 0 toFixed 8,
    [_this](Magic_Variables#this) <select> 1 toFixed 8,
    [_this](Magic_Variables#this) <select> 2 toFixed 8
    ]
    };
    <str> <getPos> <player>; // "[3231.05,171.802,0.00143862]"
    <getPos> <player> <call> fn_posToString; // "[3231.04882813,171.80192566,0.00143862]"

Example 4:
:   Same as **Example 3** only using new alternative syntax:

    <str> <getPos> <player>; // "[3231.05,171.802,0.00143862]"
    toFixed 8;
    <str> <getPos> <player>; // "[3231.04882813,171.80192566,0.00143862]"

Example 5:
:   <systemChat> <str> <position> <player>; // [11580.3,11797.7,0.00146675]
    <call>
    {
    toFixed 6;
    <systemChat> <str> <position> <player>; // [11580.341797,11797.737305,0.001467]
    };
    <systemChat> <str> <position> <player>; // [11580.341797,11797.737305,0.001467]
    toFixed -1;
    <systemChat> <str> <position> <player>; // [11580.3,11797.7,0.00146675]

    Ideal to be used when saving data to a database when more precise positioning is required.

Example 6:
:   <str> (<pi>[/](a___b)100000); // "3.14159e-005" - scientific notation
    (<pi>[/](a___b)100000) toFixed 10; // "0.0000314159" - no scientific notation
    <str> <pi>; // "3.14159" - 6 significant figures (default)
    <pi> toFixed 6; // "3.141593" - forced to 7 significant figures
    <pi> toFixed 7; // "3.1415927" - forced to 8 significant figures

### Additional Information

See also:
:   [toString](toString "toString") [toArray](toArray "toArray") [toLower](toLower "toLower") [toUpper](toUpper "toUpper") [toLowerANSI](toLowerANSI "toLowerANSI") [toUpperANSI](toUpperANSI "toUpperANSI")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=toFixed&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Sep 02, 2016 - 21:56 (UTC)
:   <parseNumber> (3.56346 toFixed 4); // 0.0026 ms (10000 cycles)
    [3.5634,4] <call> <BIS_fnc_cutDecimals>; // 0.0111 ms (10000 cycles)

Retrieved from "<https://community.bistudio.com/wiki?title=toFixed&oldid=369349>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")