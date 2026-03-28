From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Return texture information - resolution in pixels (mipmap level 0) and average colour. Multiply the pixel values by [pixelW](pixelW "pixelW") and [pixelH](pixelH "pixelH") to get screen coordinates.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   getTextureInfo texture

Parameters:
:   texture: [String](String "String") - texture path (.paa, .jpg, .ogv)

Return Value:
:   [Array](Array "Array") with [width, height, rgbaAverageColour]

    * width: [Number](Number "Number")
    * height: [Number](Number "Number")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") rgbaAverageColour: [Color (RGBA)](Color "Color")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   getTextureInfo [texture, sizeH]

Parameters:
:   texture: [String](String "String") - texture path (.paa, .jpg, .ogv)
:   sizeH: [Number](Number "Number") - texture height in screen size

Return Value:
:   [Array](Array "Array") with [width, height] - width and height of the texture in screen units

### Examples

Example 1:
:   getTextureInfo "a3\characters_f\blufor\data\clothing1_co.paa"; // [2048, 2048, [0.458824, 0.427451, 0.34902, 1]]

Example 2:
:   getTextureInfo ["\A3\UI_f\Data\Logos\arma3_shadow_ca.paa", 0.1]; // [0.150111, 0.1]

### Additional Information

See also:
:   [pixelW](pixelW "pixelW") [pixelH](pixelH "pixelH") [getModelInfo](getModelInfo "getModelInfo") [supportInfo](supportInfo "supportInfo") [getObjectType](getObjectType "getObjectType") [getObjectTextures](getObjectTextures "getObjectTextures")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getTextureInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getTextureInfo&oldid=377667>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")