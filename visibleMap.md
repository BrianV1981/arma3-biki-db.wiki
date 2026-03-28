From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return true if the main map is shown (active). In Arma 3 it also returns true if the respawn screen map is visible.

Groups:
:   [Map](offline_stub "Category:Command Group: Map")[Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   visibleMap

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (visibleMap) <then> { <hint> "You're showing the map !" };

### Additional Information

See also:
:   [forceMap](forceMap "forceMap") [openMap](openMap "openMap")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=visibleMap&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[3.JgKp James](offline_stub "User:3.JgKp James") - [c](offline_stub "Special:Contributions/3.JgKp James")
:   Posted on Nov 13, 2017 - 15:14 (UTC)
:   visibleMap does not work in all cases where a map might be part of a dialog like in a uav terminal or in a artillery computer dialog.
    Some of these cases can be covered with an [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") of type ["Map"](Arma_3__Mission_Event_Handlers#Map "Arma 3: Mission Event Handlers").
    Just use the two magic variables 'mapIsOpened' and 'mapIsForced'. Skeleton might look something like:

    // update marker as long as map is open (works for UAV stations as well)
    J_myGPSEH [=](a___b) <addMissionEventHandler> ["Map", {
    <params> ["_mapIsOpened", "_mapIsForced"];
    <if> (_mapIsOpened) <then>
    {
    <systemChat> "GPS active";
    J_var_GPSOn [=](a___b) <true>;
    // no sheduled environment -> create one
    /* Triggered when map is opened or closed either by user action or script command openMap. */
    0 <spawn> {
    <waitUntil> {
    // ... // do something as long as map is open
    <not> J_var_GPSOn;
    };
    };
    }
    <else>
    {
    J_var_GPSOn [=](a___b) <false>;
    <systemChat> "GPS inactive";
    };
    }];

Retrieved from "<https://community.bistudio.com/wiki?title=visibleMap&oldid=376117>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Map](offline_stub "Category:Command Group: Map")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")