From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns all Thermal Imaging parameters.

    | Parameter | Default Value | Description |
    | --- | --- | --- |
    | OutputRangeStart | 0.1 | Thermal output minimal value |
    | OutputRangeWidth | 0.8 | Thermal output width |
    | FilmGrain | 1 | Film grain |
    | Blur | 1 | Blur |
    | UpdateHistogram | 1 | Histogram |
    | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") MaxResolution | -1 | Maximum vertical resolution |

    ⓘ

    * The output formula is as follows: OutputRangeStart + *thermalValue* × OutputRangeWidth, making the default range 0.1..0.9.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") The MaxResolution setting takes into account the aspect ratio of the screen. A value of 1080 on a 16:9 screen provides a resolution of 1920×1080.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   getTIParameters

Return Value:
:   [HashMap](HashMap "HashMap") format [["OutputRangeStart", 0.1], ["OutputRangeWidth", 0.8]]

### Examples

Example 1:
:   <if> (getTIParameters <get> "OutputRangeStart" [==](a____b) 0.1) <then> { <hint> "default Start" };

### Additional Information

See also:
:   [setTIParameter](setTIParameter "setTIParameter") [setCamUseTI](setCamUseTI "setCamUseTI") [disableTIEquipment](disableTIEquipment "disableTIEquipment")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getTIParameters&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getTIParameters&oldid=378062>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")