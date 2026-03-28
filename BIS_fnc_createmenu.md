From Bohemia Interactive Community

(Redirected from [BIS fnc createmenu](index "BIS fnc createmenu"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Create custom commanding menu (with multiple pages if necessary).

Execution:
:   [call](call "call")

Groups:
:   [Communication Menu](offline_stub "Category:Function Group: Communication Menu")

### Syntax

Syntax:
:   [namePath, variable, itemDetails, subMenu, codeStr, parameters, showKey] call BIS_fnc_createMenu

Parameters:
:   namePath: [String](String "String") or [Array](Array "Array") - can be one of:

    * [String](String "String") - menu name
    * [Array](Array "Array") - format [menuName, context]
:   variable: [String](String "String") - variable in which will be menu params stored (as *variable*_0, *variable*_1 etc)
:   itemDetails: [Array](Array "Array") - menu items, format can be one of:

    * [items]
    * [[items], [itemNames], [itemEnable]] if custom parameters are to be set (names, enable values)
:   subMenu: [String](String "String") - name of the submenu which will open when item is activated. Name of the selected item is passed to string as %1
:   codeStr: [String](String "String") - expression which is executed when *item* is activated; item's name is passed to string as %1, ID as %2, *parameters* (below) as %3
:   parameters: [Anything](Anything "Anything") - (Optional) passed to *codeStr* as %3
:   showKey: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to hide number shortcuts

Return Value:
:   [Boolean](Boolean "Boolean") - always [true](true "true")

### Examples

Example 1:
:   ["Menu", "b", ["first", "second"], "","hint 'ahoj'"] <call> BIS_fnc_createMenu;
    <showCommandingMenu> "#USER:b_0";

Example 2:
:   <private> _itemDetails [=](a___b) [["firstData", "secondData"], ["First", "Second"]];
    ["Menu", "b", _itemDetails, "", "hint (str '%1' + str '%2' + str '%3')"] <call> BIS_fnc_createMenu;
    <showCommandingMenu> "#USER:b_0";

### Additional Information

See also:
:   [Conversations](Conversations "Conversations")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_createMenu&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_createMenu&oldid=376525>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Communication Menu](offline_stub "Category:Function Group: Communication Menu")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")