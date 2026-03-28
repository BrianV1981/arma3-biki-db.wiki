From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.02") [1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Changes the center of mass of an object smoothly during the given time (in seconds). A time of zero (or using the alternative syntax) means an immediate change.

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   myObject setCenterOfMass [centerOfMass, time]

Parameters:
:   myObject: [Object](Object "Object")
:   centerOfMass: [PositionRelative](Position#PositionRelative "Position") - relative to the model centre
:   time: [Number](Number "Number") - transition time, 0 for instant center of mass transfer

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   myObject setCenterOfMass centerOfMass

Parameters:
:   myObject: [Object](Object "Object")
:   centerOfMass: [PositionRelative](Position#PositionRelative "Position") - relative to the model centre

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myObject setCenterOfMass [[0,-1,0], 0.5];

Example 2:
:   myObject setCenterOfMass [0,-1,0];

### Additional Information

See also:
:   [getCenterOfMass](getCenterOfMass "getCenterOfMass") [setMass](setMass "setMass") [getMass](getMass "getMass")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCenterOfMass&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 20 Jun, 2014 - 12:50

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5")
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.22") [1.22](offline_stub "Category:Introduced with Arma 3 version 1.22") A quick reference:

    | category | [setMass](setMass "setMass") | setCenterOfMass |
    | --- | --- | --- |
    | unit | The larger the mass is, the easier a unit will physically fatigued | N/A |
    | aircraft | The larger the mass is, the more sensitive an aircraft will react to joystick, vice versa. | Aircraft slant due to center change accordingly, and the position of the camera view will be altered relatively at the same time. (3rd person view) |
    | vehicle | The larger the mass is, the slower a vehicle drives (Ships will sink), vice versa. (Land vehicle performs like a bouncing ball while ships accelerated pretty speedy.) | Vehicle slant due to center change accordingly. |

Retrieved from "<https://community.bistudio.com/wiki?title=setCenterOfMass&oldid=377797>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")