From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Displays a text message in the center of the screen. The text can be displayed on multiple lines by using "\n" new line characters: cutText ["line1\nline2\nline3", "PLAIN"];

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    For greater efficiency and ease of modability it is recommended to use named layers through the alternative syntax.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   cutText [text, type, speed, showInMap, isStructuredText, drawOverHUD]

Parameters:
:   text: [String](String "String") - text to be displayed
:   type: [String](String "String") - one of "PLAIN", "PLAIN DOWN", "BLACK", "BLACK FADED", "BLACK OUT", "BLACK IN", "WHITE OUT" and "WHITE IN". See [Title Effect Types](Title_Effect_Type "Title Effect Type") for more information about these values.
:   speed: [Number](Number "Number") - (Optional, default 1) time in seconds to fade in resource. If 0 or less, default value is used

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
:   showInMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to hide the text when the map is opened

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")
:   isStructuredText: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to switch support for [Structured Text](Structured_Text "Structured Text") formatting - see [Example 4](#Example_4)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")
:   drawOverHUD: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to show the text under in-game HUD

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

### Alternative Syntax

Syntax:
:   layer cutText [text, type, speed, showInMap, isStructuredText, drawOverHUD]

Parameters:
:   layer: [Number](Number "Number") or [String](String "String")

    * [Number](Number "Number") - layer number on which the effect is shown, where 0 is the back most. Layer number is rounded to the nearest integer and also cannot be negative. Layer 99.5 will be treated as layer 100.
    * [String](String "String") - layer name on which the effect is shown. Layer names are CaSe SeNsItIvE.
:   text: [String](String "String") - text to be displayed
:   type: [String](String "String") - one of "PLAIN", "PLAIN DOWN", "BLACK", "BLACK FADED", "BLACK OUT", "BLACK IN", "WHITE OUT" and "WHITE IN". See [Title Effect Types](Title_Effect_Type "Title Effect Type") for more information about these values.
:   speed: [Number](Number "Number") - (Optional, default -1) time in seconds to fade in resource. If 0 or less, default value is used
:   showInMap: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to hide the text when the map is opened

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.74") [1.74](offline_stub "Category:Introduced with Arma 3 version 1.74")
:   isStructuredText: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to switch support for [Structured Text](Structured_Text "Structured Text") formatting - see [Example 4](#Example_4)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.16") [2.16](offline_stub "Category:Introduced with Arma 3 version 2.16")
:   drawOverHUD: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to show the text under in-game HUD

Return Value:
:   * [Nothing](Nothing "Nothing") when *layer* is a [Number](Number "Number")
    * [Number](Number "Number") when *layer is a [String](String "String")*

### Examples

Example 1:
:   cutText ["", "BLACK OUT"];
    cutText ["Hello World!", "PLAIN", 2];

Example 2:
:   2 cutText ["Hello World!", "PLAIN", 2]; // returns nothing

Example 3:
:   <private> _layer1 [=](a___b) "normal" cutText ["In The Centre", "PLAIN"];
    <private> _layer2 [=](a___b) "down" cutText ["At The Bottom", "PLAIN DOWN"];

Example 4:
:   cutText ["<t color='#ff0000' size='5'>RED ALERT!</t><br/>***********", "PLAIN", -1, <true>, <true>];

### Additional Information

See also:
:   [allCutLayers](allCutLayers "allCutLayers") [titleText](titleText "titleText") [cutRsc](cutRsc "cutRsc") [cutObj](cutObj "cutObj") [cutFadeOut](cutFadeOut "cutFadeOut") [allActiveTitleEffects](allActiveTitleEffects "allActiveTitleEffects") [activeTitleEffectParams](activeTitleEffectParams "activeTitleEffectParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=cutText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=cutText&oldid=347960>"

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