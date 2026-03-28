From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Defines an action performed after the preload screen finished. Preload event occurs after briefing screen on mission start.

    ⚠

    This event handler also fires on client after user closes the main map.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    * Since Arma 3 v1.58 a stackable version of this EH is available: [PreloadFinished](Arma_3__Mission_Event_Handlers#PreloadFinished "Arma 3: Mission Event Handlers")
    * Before that, the [BIS_fnc_addStackedEventHandler](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler") and [BIS_fnc_removeStackedEventHandler](BIS_fnc_removeStackedEventHandler "BIS fnc removeStackedEventHandler") functions should be used instead.

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   onPreloadFinished command

Parameters:
:   command: [String](String "String") or [Code](Code "Code")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   onPreloadFinished {TAG_ReceivingScreenDone [=](a___b) <true>};

Example 2:
:   // removes the event immediately after the first run again
    onPreloadFinished { TAG_ReceivingScreenDone [=](a___b) <true>; onPreloadFinished "" };

### Additional Information

See also:
:   [onPreloadStarted](onPreloadStarted "onPreloadStarted")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=onPreloadFinished&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2009-07-24

[Tophe](offline_stub "User:Tophe (page does not exist)")
:   There is a bug in Arma 2 that will make this command execute every time the screen with "Receiving..." has been displayed.  
    If this code is put in the Init.sqf it will run the startcam.sqf script when the loading screen has disappeared

    onPreloadFinished '[fire1] execVM "scripts\startcam.sqf"';

    It will however also run every time a player change graphics settings, alt-tab or do anything else that will trigger the loading screen.  
    You will have to script around it with if statements to get it to run only in the beginning of the mission.

Retrieved from "<https://community.bistudio.com/wiki?title=onPreloadFinished&oldid=369526>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")