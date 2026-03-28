From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.74") [0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")

Hover & click on the images for description

### Description

Description:
:   Sets picture to item selected by path. IDC means id of parent Tree View. Name is picture name. The picture is searched in the mission directory.

    ⓘ

    * Adding pictures to lists is very slow. In order to prevent the filling of the list to be slowed down, add the pictures in a **scheduled** environment - See [Example 3](#Example_3).

    One drawback of this method is that sorting the entries is not easily possible.

    * If not all items have a picture but you still want them to be aligned at the front, use a [Procedural Texture](Procedural_Textures "Procedural Textures") that is transparent #(rgb,32,32,3)color(1,1,1,0).

Groups:
:   [GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

### Syntax

Syntax:
:   tvSetPicture [idc, path, name]

Parameters:
:   idc: [Number](Number "Number")
:   path: [Array](Array "Array") of [Numbers](Number "Number")
:   name: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control tvSetPicture [path, name]

Parameters:
:   control: [Control](Control "Control")
:   path: [Array](Array "Array") of [Numbers](Number "Number")
:   name: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   tvSetPicture [101, [0], "picture"];

Example 2:
:   _ctrl tvSetPicture [[0,0,0], <getText> (<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) "optic_NVS" [>>](config_greater_greater_name) "picture")];

Example 3:
:   Adding images in a scheduled environment:

    <private> _path [=](a___b) _ctrlTV <tvAdd> [[], "Some Entry"];
    [_ctrlTV, _path] <spawn> {
    ([_this](Magic_Variables#this) <select> 0) <tvSetPictureRight> [[[_this](Magic_Variables#this) <select> 1], "someImage.paa"];
    };

### Additional Information

See also:
:   [tvPicture](tvPicture "tvPicture") [tvSetPictureColor](tvSetPictureColor "tvSetPictureColor") [tvSetPictureRight](tvSetPictureRight "tvSetPictureRight") [tvSetPictureRightColor](tvSetPictureRightColor "tvSetPictureRightColor")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=tvSetPicture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=tvSetPicture&oldid=373154>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.74](offline_stub "Category:Introduced with Arma 3 version 0.74")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Tree View](offline_stub "Category:Command Group: GUI Control - Tree View")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")