From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Draws a laserbeam and a lightpoint at the impact location of the laser.  
    This command has to be executed every frame - see [Arma 3: Mission Event Handlers - Draw3D](Arma_3__Mission_Event_Handlers#Draw3D "Arma 3: Mission Event Handlers").  
    Lasers drawn with this command are subject to the same limitations as weapon attachment lasers. These limitations are defined in the CfgIRLaserSettings config class.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")[Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   drawLaser [position, direction, beamColor, dotColor, dotSize, beamThickness, beamMaxLength, isIR]

Parameters:
:   position: [PositionASL](Position#PositionASL "Position") - the laser's origin position
:   direction: [Array](Array "Array") of [Vector3D](Vector3D "Vector3D") - the laser's direction vector
:   beamColor: [Color (RGB)](Color "Color") - laser beam color. The values can go way above the usual 0..1 range as they also act as emissivity brightness
:   dotColor: [Color (RGB)](Color "Color") or [Empty Array](Array "Array") - impact dot color. Set to [] to use the same value as *beamColor*.
:   dotSize: [Number](Number "Number") - impact dot size; if set to 0 the impact dot will not render
:   beamThickness: [Number](Number "Number") - laser beam's thickness scale; if set to 0, the beam will not render
:   beamMaxLength: [Number](Number "Number") - (Optional, default -1) laser beam's maximum length. -1 means maximum length (defined in CfgIRLaserSettings), 0 means no length at all and the command is ignored
:   isIR: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) whether the laser and impact dot are only visible with Night Vision / Thermal Imaging

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Give the player a laser eye:

    <addMissionEventHandler> ["Draw3D", {
    drawLaser [
    <eyePos> <player> <vectorAdd> [0, 0, 0.1],
    <getCameraViewDirection> <player>,
    [1000, 0, 0], // Bright red
    [],
    5,
    20,
    -1,
    <false>
    ];
    }];

### Additional Information

See also:
:   [drawIcon3D](drawIcon3D "drawIcon3D") [drawLine3D](drawLine3D "drawLine3D") [Arma 3: Mission Event Handlers - Draw3D](Arma_3__Mission_Event_Handlers#Draw3D "Arma 3: Mission Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawLaser&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=drawLaser&oldid=377735>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")