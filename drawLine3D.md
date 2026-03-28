From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Draws a line of a given colour between two 3D positions in the current frame. To be used mostly in a ["Draw3D"](Arma_3__Mission_Event_Handlers#Draw3D "Arma 3: Mission Event Handlers") [mission event handler](addMissionEventHandler "addMissionEventHandler").

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   drawLine3D [start, end, color, width]

Parameters:
:   start: [PositionAGL](Position#PositionAGL "Position")
:   end: [PositionAGL](Position#PositionAGL "Position")
:   color: [Color (RGBA)](Color "Color")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   width: [Number](Number "Number") - (Optional, default 3)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <onEachFrame> {
    drawLine3D [<getPos> <player>, <getPos> <cursorTarget>, [1,1,1,1]];
    };

### Additional Information

See also:
:   [drawIcon3D](drawIcon3D "drawIcon3D") [ASLToAGL](ASLToAGL "ASLToAGL")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=drawLine3D&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 31, 2013 - 09:27 (UTC)
:   As the command syntax indicates, this command expects starting and ending position in format [PositionAGL](Position#PositionAGL "Position") meaning that over the land it expects [PositionATL](Position#PositionATL "Position") and over the sea [PositionASLW](Position#PositionASLW "Position"). Use additional [ASLToAGL](ASLToAGL "ASLToAGL") and [AGLToASL](AGLToASL "AGLToASL") commands wherever is necessary.

    <addMissionEventHandler> ["Draw3D", {
    drawLine3D [<ASLToAGL> <eyePos> soldier1, <ASLToAGL> <eyePos> soldier2, [1,0,0,1]];
    }];

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Feb 18, 2015 - 02:10 (UTC)
:   Visible through fog and past draw distance.

[fusselwurm](offline_stub "User:Fusselwurm") - [c](offline_stub "Special:Contributions/fusselwurm")
:   Posted on Nov 25, 2021 - 21:37 (UTC)
:   Caveat: lines invisible through MH-9 helicopter windows, see <https://feedback.bistudio.com/T66225>

Retrieved from "<https://community.bistudio.com/wiki?title=drawLine3D&oldid=377395>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")