From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98")

Hover & click on the images for description

### Description

Description:
:   Returns a list of all layers that have currently active title effect. Numbers equal to or greater than 0 represent cut layers, where as -1 represents title layer (see [Title Effect Type](Title_Effect_Type "Title Effect Type")). Named layers are represented by their respective index.

    ⓘ

    Effects created with [titleText](titleText "titleText"), [titleRsc](titleRsc "titleRsc") and [titleObj](titleObj "titleObj") commands do not have a numbered layer, so they are represented as -1 layer in the result. Effects created with [cutText](cutText "cutText"), [cutRsc](cutRsc "cutRsc") and [cutObj](cutObj "cutObj") are created either on layer 0, if no layer is specified, or on the given layer, if the layer index is specified, so they are represented by the layer index.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   allActiveTitleEffects

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") - indexes of currently active effect layer

### Examples

Example 1:
:   <cutText> ["Hello World!" ,"PLAIN", 2];
    <hint> <str> allActiveTitleEffects; // [0]

Example 2:
:   21 <cutText> ["Hello World!", "PLAIN", 2];
    <hint> <str> allActiveTitleEffects; // [21]

Example 3:
:   <cutText> ["Hello World!", "PLAIN", 2];
    <titleText> ["Hello World!", "PLAIN", 2];
    <hint> <str> allActiveTitleEffects; // [-1, 0]

### Additional Information

See also:
:   [allCutLayers](allCutLayers "allCutLayers") [cutText](cutText "cutText") [cutRsc](cutRsc "cutRsc") [cutObj](cutObj "cutObj") [cutFadeOut](cutFadeOut "cutFadeOut") [titleText](titleText "titleText") [titleRsc](titleRsc "titleRsc") [titleObj](titleObj "titleObj") [titleFadeOut](titleFadeOut "titleFadeOut") [activeTitleEffectParams](activeTitleEffectParams "activeTitleEffectParams") [Title Effect Type](Title_Effect_Type "Title Effect Type")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allActiveTitleEffects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allActiveTitleEffects&oldid=377719>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.98](offline_stub "Category:Introduced with Arma 3 version 1.98")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")