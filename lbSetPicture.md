From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the left picture in the row with given index of [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") or [CT_COMBO](CT_COMBO "CT COMBO"). The picture is searched for in the mission directory, the dtaExt subdirectory of the campaign directory and the dtaExt directory and the data bank (or directory).  

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In Arma 3 it might be necessary to set the color of the picture as well with [lbSetPictureColor](lbSetPictureColor "lbSetPictureColor") as default color [0,0,0,0] makes the picture invisible.

Groups:
:   [GUI Control - ListBox](offline_stub "Category:Command Group: GUI Control - ListBox")

### Syntax

Syntax:
:   lbSetPicture [idc, index, path]

Parameters:
:   idc: [Number](Number "Number") - control IDC
:   index: [Number](Number "Number")
:   path: [String](String "String") - path to the picture

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control lbSetPicture [index, path]

Parameters:
:   control: [Control](Control "Control")
:   index: [Number](Number "Number")
:   path: [String](String "String") - path to the picture

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   lbSetPicture [101, 0, "iskoda.paa"];

Example 2:
:   _control lbSetPicture [0, "iskoda.paa"];

Example 3:
:   ⓘ

    Adding pictures to lists is very slow. In order to prevent a list filling's possible slowdown, add the pictures in the **scheduled** environment using [spawn](spawn "spawn").  
    One drawback of that method is that sorting the entries is not easily possible.

    <private> _path [=](a___b) _ctrlTV <tvAdd> [[], "Some Entry"];
    [_ctrlTV, _path] <spawn> {
    ([_this](Magic_Variables#this) <select> 0) <tvSetPictureRight> [[[_this](Magic_Variables#this) <select> 1], "someImage.paa"];
    };

### Additional Information

See also:
:   [lbPicture](lbPicture "lbPicture") [lbSetPictureColor](lbSetPictureColor "lbSetPictureColor") [lbSetPictureRight](lbSetPictureRight "lbSetPictureRight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lbSetPicture&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Sep 10, 2014 - 16:31 (UTC)
:   More information on the [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") command family can be found [here](CT_LISTBOX#Scripting_Example "CT LISTBOX").

Retrieved from "<https://community.bistudio.com/wiki?title=lbSetPicture&oldid=364161>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - ListBox](offline_stub "Category:Command Group: GUI Control - ListBox")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")