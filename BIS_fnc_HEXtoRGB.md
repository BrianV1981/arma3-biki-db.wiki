From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Convert RGBA hexcode color into RGBA array format.

Execution:
:   [call](call "call")

Groups:
:   [Math](offline_stub "Category:Function Group: Math")

### Syntax

Syntax:
:   [hexString] call BIS_fnc_HEXtoRGB

Parameters:
:   hexString: [String](String "String") - string representing **4 bytes** of HEX color

Return Value:
:   [Array](Array "Array") format [Color (RGBA)](Color "Color") - array of **4** numbers in range 0..1

### Examples

Example 1:
:   ["025D00FF"] <call> BIS_fnc_HEXtoRGB; // [0.007843, 0.843138, 0, 1]

Example 2:
:   Usually HEX code is represented as 3 bytes without alpha, so you can add it yourself:

    _hexstring [=](a___b) "025D00";
    [_hexString [+](_) "FF"] <call> BIS_fnc_HEXtoRGB; // add alpha 4th byte

### Additional Information

See also:
:   [Color (RGBA)](Color "Color") [BIS_fnc_colorConfigToRGBA](BIS_fnc_colorConfigToRGBA "BIS fnc colorConfigToRGBA") [BIS_fnc_colorRGBAtoHTML](BIS_fnc_colorRGBAtoHTML "BIS fnc colorRGBAtoHTML") [BIS_fnc_colorRGBtoHTML](BIS_fnc_colorRGBtoHTML "BIS fnc colorRGBtoHTML") [BIS_fnc_colorRGBAtoTexture](BIS_fnc_colorRGBAtoTexture "BIS fnc colorRGBAtoTexture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_HEXtoRGB&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_HEXtoRGB&oldid=378164>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Math](offline_stub "Category:Function Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")