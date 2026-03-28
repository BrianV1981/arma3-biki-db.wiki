From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Sets right picture on the tree view item defined by path.

Groups:
:   [GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

### Syntax

Syntax:
:   tvSetPictureRight [idc, path, name]

Parameters:
:   idc: [Number](Number "Number")
:   path: [Tree View Path](Tree_View_Path "Tree View Path")
:   name: [String](String "String") - picture texture

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control tvSetPictureRight [path, name]

Parameters:
:   control: [Control](Control "Control")
:   path: [Tree View Path](Tree_View_Path "Tree View Path")
:   name: [String](String "String") - picture texture

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   tvSetPictureRight [101, [0], "picture"];

Example 2:
:   _ctrl tvSetPictureRight [[0], "picture"];

### Additional Information

See also:
:   [tvPictureRight](tvPictureRight "tvPictureRight") [tvSetPicture](tvSetPicture "tvSetPicture") [tvPicture](tvPicture "tvPicture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=tvSetPictureRight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Apr 05, 2021 - 12:14 (UTC)
:   ⓘ

    Adding pictures to lists is very slow. In order to prevent the filling of the list to be slowed down, add the pictures in the **scheduled** environment.

    One drawback of that method is, that sorting the entries is not easily possible.

    <private> _path [=](a___b) _ctrlTV <tvAdd> [[], "Some Entry"];
    [_ctrlTV, _path] <spawn>
    {
    ([_this](Magic_Variables#this) <select> 0) tvSetPictureRight [[[_this](Magic_Variables#this) <select> 1], "someImage.paa"];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=tvSetPictureRight&oldid=377788>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")