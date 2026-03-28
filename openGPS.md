From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

Hover & click on the images for description

### Description

Description:
:   Opens or closes minimap if player has "ItemGPS" linked in inventory and "MinimapDisplayComponent" is not disabled with [enableInfoPanelComponent](enableInfoPanelComponent "enableInfoPanelComponent"). Returns [true](true "true") on success. If more than one minimap is open (see [infoPanels](infoPanels "infoPanels"), [infoPanel](infoPanel "infoPanel")) each call to the command will close only 1 minimap. Visibility of minimap can be checked with [visibleGPS](visibleGPS "visibleGPS") command.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   openGPS open

Parameters:
:   open: [Boolean](Boolean "Boolean") - [true](true "true") to open, [false](false "false") to close

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success

### Examples

Example 1:
:   <player> <linkItem> "ItemGPS";
    <private> _success [=](a___b) openGPS <true>;

Example 2:
:   To close all opened minimaps:

    <while> { openGPS <false> } <do> { };
    // or
    <while> { <visibleGPS> } <do> { openGPS <false> };

### Additional Information

See also:
:   [showGPS](showGPS "showGPS") [shownGPS](shownGPS "shownGPS") [visibleGPS](visibleGPS "visibleGPS")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=openGPS&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=openGPS&oldid=310316>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")