From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/9/9d/A3_BIS_fnc_initListNBoxSorting_example.jpg/300px-A3_BIS_fnc_initListNBoxSorting_example.jpg)](offline_stub)

    A GUI using BIS_fnc_initListNBoxSorting

    Automatically creates buttons and sets them up so they can be used to sort a [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX"). The buttons will automatically be resized to fit the column width of **ctrlFilter**.

    By default, the **ctrlContent** columns are sorted by [lnbText](lnbText "lnbText") (using [lnbSort](lnbSort "lnbSort")). If a specific column should be sorted by [lnbValue](lnbValue "lnbValue") (using [lnbSortByValue](lnbSortByValue "lnbSortByValue")) instead, then something needs to be set in the data of the corresponding **ctrlFilter** column (literally *something*, the condition in the source code is (_ctrlFilter <lnbData> [0, _i]) [!=](a____b) "").

    Regarding **ctrlFilter**:

    * The position and size of this control define where the buttons for sorting are created, thus it should be placed above **ctrlContent** and its columns should have the same size as the columns of **ctrlContent**.
    * The text set in the columns is displayed as text for the buttons (the buttons are actually transparent).
    * The control can also be part of a [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP"). If that is the case, the buttons will be created as children of that group.
    * To keep a uniform style between vanilla and custom controls it is recommended to create a background with [CT_STATIC](CT_STATIC "CT STATIC") behind **ctrlFilter** with `colorBackground[] = { 0, 0, 0, 1 };`.

    See [CT LISTNBOX - BIS_fnc_initListNBoxSorting Example](CT_LISTNBOX#BIS_fnc_initListNBoxSorting_Example "CT LISTNBOX") for a full example including a config.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [ctrlFilter, ctrlContent, columnIndexes, idc] call BIS_fnc_initListNBoxSorting

Parameters:
:   ctrlFilter: [Control](Control "Control") - dummy [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") control used for setting up the filter.
:   ctrlContent: [Control](Control "Control") - the [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") which actually contains the sortable content.
:   columnIndexes: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default: []) these are the column indexes of *ctrlContent* which should be sortable. An empty array means all columns are sortable.
:   idc: [Number](Number "Number") - (Optional, default: 200) used to assign IDCs to the buttons created by this function. The first button has **idc**, the second button has **idc** + 1 and so on.

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success, otherwise [false](false "false")

### Examples

Example 1:
:   [_lnbFilter, _lnbContent, [0,1,2,3]] <call> BIS_fnc_initListNBoxSorting;

### Additional Information

See also:
:   [BIS_fnc_initSliderValue](BIS_fnc_initSliderValue "BIS fnc initSliderValue")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initListNBoxSorting&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initListNBoxSorting&oldid=349789>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")