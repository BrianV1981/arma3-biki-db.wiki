From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Sorts given multi-column ListNBox in the given column by either [lnbText](lnbText "lnbText"), [lnbValue](lnbValue "lnbValue") or [lnbData](lnbData "lnbData") in normal or reversed order, using case-sensitive or case-insensitive comparison. Unlike the older **lnbSortXXX** commands, this command supports UNICODE characters out of the box.  
    When sorting by "VALUE", the rows with the same [lnbValue](lnbValue "lnbValue") will additionally be sorted by [lnbText](lnbText "lnbText") in the order specified by the *reversedOrder* flag, text specified by `useTextRight` flag and case-sensitivity specified by `caseSensitive` flag.

    ⚠

    * This command supports referencing control via IDC as well, but as with any use of IDC in UI [Control](Control "Control") commands, a [dialog](dialog "dialog") should be present, i.e. UI user interaction is created with [createDialog](createDialog "createDialog") rather than [createDisplay](createDisplay "createDisplay").
    * As this command supports UNICODE by default, which may result in slower sorting, you can switch it off with unicodeOff param.

Groups:
:   [GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

### Syntax

Syntax:
:   [controlOrIDC, column] lnbSortBy [sortByType, reversedOrder, caseSensitive, useTextRight, unicodeOff]

Parameters:
:   controlOrIDC: [Control](Control "Control") or [Number](Number "Number") - the ListNBox control or its IDC
:   column: [Number](Number "Number") - column to sort (starts with 0)
:   sortByType: [String](String "String") - (Optional, default "TEXT") one of:

    * "TEXT"
    * "VALUE"
    * "DATA"
:   reversedOrder: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") for sorting in reversed order
:   caseSensitive: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") for using case-sensitive comparison
:   useTextRight: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to sort by  [text right](lnbSetTextRight "lnbSetTextRight")
:   unicodeOff: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to switch off UNICODE conversion for faster sorting

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <with> <uiNamespace> <do>
    {
    <private> _column [=](a___b) 1;
    <private> _lnb [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty" <ctrlCreate> ["RscListNBox", -1];
    _lnb <ctrlSetPosition> [0,0,1,1];
    _lnb <ctrlCommit> 0;
    <lnbClear> _lnb;
    {
    _lnb <lnbAddRow> [<format> ["Row %1", [_forEachIndex](Magic_Variables#forEachIndex)], [_x](Magic_Variables#x) <select> 0];
    _lnb <lnbSetValue> [[[_forEachIndex](Magic_Variables#forEachIndex), _column], [_x](Magic_Variables#x) <select> 1];
    }
    <forEach> [["В",1], ["Я",0], ["Б",1], ["Ю",0], ["А",1]];
    [_lnb, _column] lnbSortBy ["VALUE", <true>, <false>];
    };

### Additional Information

See also:
:   [lbSortBy](lbSortBy "lbSortBy") [lnbSort](lnbSort "lnbSort") [lnbSortByValue](lnbSortByValue "lnbSortByValue") [lbSort](lbSort "lbSort") [lbSortByValue](lbSortByValue "lbSortByValue") [tvSort](tvSort "tvSort") [tvSortByValue](tvSortByValue "tvSortByValue") [sort](sort "sort")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lnbSortBy&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=lnbSortBy&oldid=352015>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")