From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   This command sets random heading on the player's compass (both in map and in 3D view) with given frequency, which is also randomised.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   setCompassOscillation [angle, frequencyMin, frequencyMax]

Parameters:
:   angle: [Number](Number "Number") - heading deviation angle in [radians](rad "rad"); the random angle will be picked up from [-angle...+angle] range
:   frequencyMin: [Number](Number "Number") - lower bound of heading change in seconds
:   frequencyMax: [Number](Number "Number") - higher bound of heading change in seconds

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Set compass to oscillate every second within -90/+90 degrees:

    setCompassOscillation [<rad> 90, 1, 1];

Example 2:
:   Change heading every 60 to 90 seconds:

    setCompassOscillation [<rad> 180, 60, 90];

Example 3:
:   Make compass go crazy:

    setCompassOscillation [<rad> 360, 0.1, 0.2];

Example 4:
:   Reset to default behaviour:

    setCompassOscillation [-1, 0, 0];

### Additional Information

See also:
:   [visibleCompass](visibleCompass "visibleCompass") [shownCompass](shownCompass "shownCompass") [shownCuratorCompass](shownCuratorCompass "shownCuratorCompass") [showCompass](showCompass "showCompass") [showCuratorCompass](showCuratorCompass "showCuratorCompass") [setCompassDeclination](setCompassDeclination "setCompassDeclination")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCompassOscillation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setCompassOscillation&oldid=351911>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")