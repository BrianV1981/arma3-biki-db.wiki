From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   | Time | sunOrMoon |
    | --- | --- |
    | 12:00 | 1 |
    | (...) | 1 |
    | 18:39 | 0.911201 |
    | 18:42 | 0.576303 |
    | 18:45 | 0.240862 |
    | 18:48 | 0 |
    | (...) | 0 |
    | 06:00 | 0.695308 |
    | 06:03 | 0.739519 |
    | 06:09 | 1 |
    | (...) | 1 |

    Returns the moon to sun transition state in range 0..1.  
    The return value is either 0 or 1 most of the time, the in-between values only returned during a few minutes in the morning and in the evening, depending on the [date](date "date"), and could be similar to shown here:

    * [![Sunrise in Arma 3 VR](/wikidata/images/thumb/b/bd/sunOrMoon_VR_up.png/416px-sunOrMoon_VR_up.png)](offline_stub "Sunrise in Arma 3 VR")

      Sunrise in Arma 3 VR
    * [![Sunset in Arma 3 VR](/wikidata/images/thumb/8/8b/sunOrMoon_VR_down.png/416px-sunOrMoon_VR_down.png)](offline_stub "Sunset in Arma 3 VR")

      Sunset in Arma 3 VR

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   sunOrMoon

Return Value:
:   [Number](Number "Number") - 0 for night (moon), 1 for day (sun)

### Examples

Example 1:
:   <private> _transitionState [=](a___b) sunOrMoon;

### Additional Information

See also:
:   [moonIntensity](moonIntensity "moonIntensity") [moonPhase](moonPhase "moonPhase")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=sunOrMoon&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=sunOrMoon&oldid=363669>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")