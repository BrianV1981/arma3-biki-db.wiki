From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.74") [0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")

Hover & click on the images for description

### Description

Description:
:   Sets cursor to given item on given path. IDC means id of parent Tree View. To deselect all items use [-1] for the path param (*available since Arma 3 v1.56*)

Groups:
:   [GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

### Syntax

Syntax:
:   tvSetCurSel [idc, path]

Parameters:
:   idc: [Number](Number "Number")
:   path: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control tvSetCurSel path

Parameters:
:   control: [Control](Control "Control")
:   path: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   tvSetCurSel [101, [0]];

Example 2:
:   _ctrl tvSetCurSel [0,0,0];

Example 3:
:   0 <spawn>
    {
    <disableSerialization>;
    _CT_TREE [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscTree", -1];
    _CT_TREE <ctrlSetPosition> [0,0,0.3,1];
    _CT_TREE <ctrlCommit> 0;
    _CT_TREE <tvAdd> [[],"Parent_A"];
    _CT_TREE <tvAdd> [[0],"Child_A"];
    _CT_TREE <tvAdd> [[0,0],"Grandchild_A"];
    _CT_TREE <tvAdd> [[],"Parent_B"];
    _CT_TREE <tvAdd> [[1],"Child_B"];
    <sleep> 1;
    <hint> "SELECT [0,0,0]";
    _CT_TREE tvSetCurSel [0,0,0];
    <sleep> 2;
    <hint> "DESELECT ALL";
    _CT_TREE tvSetCurSel [-1];
    };

### Additional Information

See also:
:   [tvAdd](tvAdd "tvAdd") [tvClear](tvClear "tvClear") [tvCollapse](tvCollapse "tvCollapse") [tvCount](tvCount "tvCount") [tvCurSel](tvCurSel "tvCurSel") [tvData](tvData "tvData") [tvDelete](tvDelete "tvDelete") [tvExpand](tvExpand "tvExpand") [tvPicture](tvPicture "tvPicture") [tvSetData](tvSetData "tvSetData") [tvSetPicture](tvSetPicture "tvSetPicture") [tvSetValue](tvSetValue "tvSetValue") [tvSort](tvSort "tvSort") [tvSortByValue](tvSortByValue "tvSortByValue") [tvText](tvText "tvText") [tvValue](tvValue "tvValue")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=tvSetCurSel&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=tvSetCurSel&oldid=369062>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")