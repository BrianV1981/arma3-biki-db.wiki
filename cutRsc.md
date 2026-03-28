From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Display a resource defined in RscTitles of the mission's [Description.ext](Description.ext "Description.ext"), the campaign's description.ext or the global config.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    For greater efficiency and ease of modability, it is recommended to use named layers available with [String](String "String") and [Syntax 2](#Syntax_2).

    ⚠

    To avoid conflicts with existing layers it is recommended to register a layer with [BIS_fnc_rscLayer](BIS_fnc_rscLayer "BIS fnc rscLayer") and to start the name with a TAG:

    ("TAG_myLayer" <call> <BIS_fnc_rscLayer>) cutRsc ["myRsc", "PLAIN"];
    "TAG_myLayer" cutRsc ["myRsc", "PLAIN"];

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   cutRsc [class, effect, speed, showInMap, drawOverHUD]

Parameters:
:   class: [String](String "String") - the class name of the resource. ("Default" will remove the current resource.)
:   effect: [String](String "String") - one of "PLAIN", "PLAIN DOWN", "BLACK", "BLACK FADED", "BLACK OUT", "BLACK IN", "WHITE OUT" and "WHITE IN". See [Title Effect Types](Title_Effect_Type "Title Effect Type") for more information about these values.
:   speed: [Number](Number "Number") - (Optional, default -1) time in seconds to fade in resource.
:   showInMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to hide the text when the map is opened.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")
:   drawOverHUD: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to show the resource under in-game HUD (for example, a binocular effect)

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   layer cutRsc [class, effect, speed, showInMap, drawOverHUD]

Parameters:
:   layer: [Number](Number "Number") or [String](String "String")

    * [Number](Number "Number") - layer number on which the effect is shown, where 0 is the back most. Layer number is rounded to the nearest integer and also cannot be negative. Layer 99.5 will be treated as layer 100
    * [String](String "String") - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58") layer name on which the effect is shown. Layer names are **CaSe SeNsItIvE**.
:   class: [String](String "String") - the class name of the resource. ("Default" will remove the current resource.)
:   effect: [String](String "String") - one of "PLAIN", "PLAIN DOWN", "BLACK", "BLACK FADED", "BLACK OUT", "BLACK IN", "WHITE OUT" and "WHITE IN". See [Title Effect Types](Title_Effect_Type "Title Effect Type") for more information about these values.
:   speed: [Number](Number "Number") - (Optional, default -1) time in seconds to fade in resource.
:   showInMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to hide the text when the map is opened.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")
:   drawOverHUD: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to show the resource under in-game HUD (for example, a binocular effect)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   cutRsc ["binocular", "PLAIN"];
    cutRsc ["binocular", "PLAIN", 2];
    cutRsc ["binocular", "PLAIN", 2, <false>];

Example 2:
:   2 cutRsc ["binocular", "PLAIN", 2];

Example 3:
:   "layer1" cutRsc ["binocular", "PLAIN", 2];

Example 4:
:   // create IGUI display
    // such display can be closed with closeDisplay command or by overwriting the same cut layer with another output.
    // note that "Unload" EH for some reason does not work with such display.
    "someLayer" cutRsc ["RscTitleDisplayEmpty", "PLAIN"];
    <private> _display [=](a___b) <uiNamespace> <getVariable> "RscTitleDisplayEmpty";

### Additional Information

See also:
:   [allCutLayers](allCutLayers "allCutLayers") [titleRsc](titleRsc "titleRsc") [cutText](cutText "cutText") [cutObj](cutObj "cutObj") [cutFadeOut](cutFadeOut "cutFadeOut") [setTitleEffect](setTitleEffect "setTitleEffect") [allActiveTitleEffects](allActiveTitleEffects "allActiveTitleEffects") [activeTitleEffectParams](activeTitleEffectParams "activeTitleEffectParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=cutRsc&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Jun 30, 2008 - 08:44 (UTC)
:   Using cutRsc (instead of [titleRsc](titleRsc "titleRsc")) for a HUD has the benefits of:

    * having the HUD automatically hide itself when you access the map and redisplay itself after closing the map.
    * using the 'Direct communication' chat channel messages will not interfere with the HUD by hiding it.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 17, 2013 - 16:30 (UTC)
:   Regarding removing current resource with cutRsc ["Default", "PLAIN"]. If it does't work and it gives you error message that "Default" is not found, add it by yourself to RscTitles in [description.ext](Description.ext "Description.ext") so it looks like this:

    ```
    class RscTitles
    {
    	class Default 
    	{
    		idd = -1;
    		fadein = 0;
    		fadeout = 0;
    		duration = 0;
    	};
    };
    ```

    Alternatively, you can use cutText, yes [cutText](cutText "cutText") command to cancel your resources. As Karel Moricky explains: "All 'cut' commands are in the same layer, the same as all 'title' commands are in another one." So to remove cutRsc resource execute cutText on the same layer:

    cutRsc ["myRsc", "PLAIN"]; // show
    <cutText> ["", "PLAIN"]; // remove

    10 cutRsc ["myRsc", "PLAIN"]; // show
    10 <cutText> ["", "PLAIN"]; // remove

    Also if you use layers would be a good idea to register them with [BIS_fnc_rscLayer](BIS_fnc_rscLayer "BIS fnc rscLayer") to avoid possible clashes with other layers:

    ("myLayerName" <call> <BIS_fnc_rscLayer>) cutRsc ["myRsc", "PLAIN"]; // show
    ("myLayerName" <call> <BIS_fnc_rscLayer>) <cutText> ["", "PLAIN"]; // remove

    You can also immediately remove resource with [cutFadeOut](cutFadeOut "cutFadeOut") command:

    123 <cutFadeOut> 0;

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Apr 13, 2023 - 08:19 (UTC)
:   Layer display time seems to be display's "duration" parameter divided by "speed" provided into this command, which also acts as effect time. So to make sure your display doesn't close after a bit, have your ""duration"" at a very high number like duration [=](a___b) 1e11;

[Rpg12](offline_stub "User:Rpg12") - [c](offline_stub "Special:Contributions/Rpg12")
:   Posted on Sep 01, 2025 - 21:27 (UTC)
:   The note by Killzone_kid is no longer valid due to an arma 3 update, ensure you do this instead:

    "exampleLayer" cutRsc ["RCSDefinedLayer", "PLAIN"];

    The RCSDefinedLayer is something you define in either config.cpp or description.ext

Retrieved from "<https://community.bistudio.com/wiki?title=cutRsc&oldid=378028>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")