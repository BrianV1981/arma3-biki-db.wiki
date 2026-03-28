From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.74") [0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")

Hover & click on the images for description

### Description

Description:
:   Adds an item with given text to Tree View control. The position on Tree View where to add the item and the actual path to this item once added are different. If item is added to existing item, then parent item path is used. If no parent exists, empty array [] is used. See [Tree View Path](Tree_View_Path "Tree View Path") for more information.

Groups:
:   [GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

### Syntax

Syntax:
:   tvAdd [idc, pathParent, text]

Parameters:
:   idc: [Number](Number "Number")
:   pathParent: [Array](Array "Array") - [Tree View Path](Tree_View_Path "Tree View Path") of parent item or [] if no parent exists
:   text: [String](String "String")

Return Value:
:   [Number](Number "Number") - index of the added item relative to the branch it was added to

### Alternative Syntax

Syntax:
:   control tvAdd [pathParent, text]

Parameters:
:   control: [Control](Control "Control")
:   pathParent: [Array](Array "Array") - [Tree View Path](Tree_View_Path "Tree View Path") of parent item or [] if no parent exists
:   text: [String](String "String")

Return Value:
:   [Number](Number "Number") - index of the added item relative to the branch it was added to

### Examples

Example 1:
:   _index [=](a___b) _ctrl tvAdd [[], "Parent Item"];

Example 2:
:   _index [=](a___b) tvAdd [101, [0], "First item"];

### Additional Information

See also:
:   [tvClear](tvClear "tvClear") [tvCollapse](tvCollapse "tvCollapse") [tvCount](tvCount "tvCount") [tvCurSel](tvCurSel "tvCurSel") [tvData](tvData "tvData") [tvDelete](tvDelete "tvDelete") [tvExpand](tvExpand "tvExpand") [tvPicture](tvPicture "tvPicture") [tvSetCurSel](tvSetCurSel "tvSetCurSel") [tvSetData](tvSetData "tvSetData") [tvSetValue](tvSetValue "tvSetValue") [tvSort](tvSort "tvSort") [tvSortByValue](tvSortByValue "tvSortByValue") [tvValue](tvValue "tvValue") [tvText](tvText "tvText") [tvSetText](tvSetText "tvSetText") [tvSetPicture](tvSetPicture "tvSetPicture") [tvSetPictureColor](tvSetPictureColor "tvSetPictureColor") [tvSetPictureRight](tvSetPictureRight "tvSetPictureRight") [tvSetPictureRightColor](tvSetPictureRightColor "tvSetPictureRightColor")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=tvAdd&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=tvAdd&oldid=348792>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")