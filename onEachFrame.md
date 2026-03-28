From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63") [1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Runs given statement every frame in an [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    In order to keep compatibility between official and community content:

    * Since Arma 3 v1.58 a stackable version of this EH is available: [EachFrame Mission Event Handler](Arma_3__Mission_Event_Handlers#EachFrame "Arma 3: Mission Event Handlers")
    * Before that, the scripted version of the event handler should be used instead (using [BIS_fnc_addStackedEventHandler](BIS_fnc_addStackedEventHandler "BIS fnc addStackedEventHandler") and [BIS_fnc_removeStackedEventHandler](BIS_fnc_removeStackedEventHandler "BIS fnc removeStackedEventHandler")).

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   onEachFrame statement

Parameters:
:   statement: [String](String "String") or [Code](Code "Code")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   onEachFrame { <hintSilent> <str> <getPosWorld> <player> }; // hints position every frame

Example 2:
:   Private variables defined outside of the onEachFrame scope are not inherited:

    _myVar [=](a___b) "bob";
    MyVar [=](a___b) "bill";
    onEachFrame { <hintSilent> <str> [_myVar, MyVar]; };
    // Result: [any, "bill"]

Example 3:
:   Only one onEachFrame loop can exist at any time:

    onEachFrame { <player> <sideChat> "first"; };
    onEachFrame { <player> <sideChat> "second"; }; // replaces the first one
    onEachFrame {}; // reset to the initial state

Example 4:
:   Script suspension is not permitted within onEachFrame scope:

    // will throw an error
    onEachFrame { <sleep> 1; };

Example 5:
:   onEachFrame { <if> (<diag_frameNo> <mod> 60 <isEqualTo> 0) <then> { /* code */ } }; // executes every 60 frames (every second @ 60 FPS, every two seconds @ 30 FPS, etc)
    onEachFrame { // this version is the closest to a precise 1 second tick
    <if> (<isNil> "TAG_LastHint") <then>
    {
    TAG_LastHint [=](a___b) <diag_tickTime>;
    }
    <else>
    {
    <if> (<diag_tickTime> <-> TAG_LastHint [>=](a_greater__b) 1) <then> // set the duration in seconds here
    {
    <hint> <format> ["a second has passed (%1s since game start)", <diag_tickTime>];
    TAG_LastHint [=](a___b) <diag_tickTime>;
    };
    };
    };

### Additional Information

See also:
:   [diag_frameNo](diag_frameNo "diag frameNo") [diag_fps](diag_fps "diag fps")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=onEachFrame&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=onEachFrame&oldid=369525>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.63](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.63")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")