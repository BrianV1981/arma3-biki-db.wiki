From Bohemia Interactive Community

(Redirected from [hintCarray](index "hintCarray"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Displays a very basic message dialog in the center of the screen. Player control is taken away until "Continue" is pressed. The message dialog can be dragged around on the screen. After "Continue" has been pressed, the content of the hintC is repeated in a normal [hint](hint "hint").

    ⓘ

    In Singleplayer, the game is paused while the message dialog is visible.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")[Structured Text](offline_stub "Category:Command Group: Structured Text")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   hintC message

Parameters:
:   message: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   title hintC message

Parameters:
:   title: [String](String "String") - message title
:   message: [String](String "String"), [Structured Text](Structured_Text "Structured Text"), [Array](Array "Array") of [Strings](String "String") or [Array](Array "Array") of [Structured Text](Structured_Text "Structured Text")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   hintC "Press W to move forward";

Example 2:
:   Same as the above in Arma 3 but without second [hint](hint "hint") displayed:  

    [![HintC.jpg](/wikidata/images/thumb/1/1b/HintC.jpg/400px-HintC.jpg)](offline_stub)

    hintC "Press W to move forward";
    hintC_EH [=](a___b) <findDisplay> 57 <displayAddEventHandler> ["Unload", {
    [_this](Magic_Variables#this) <spawn> {
    [_this](Magic_Variables#this) <select> 0 <displayRemoveEventHandler> ["Unload", hintC_EH];
    <hintSilent> "";
    };
    }];

Example 3:
:   "Instructions" hintC [
    "Press W to move forward.",
    "Press S to move backwards.",
    "Use the mouse to turn right or left.",
    "Press V for weapon sights."
    ];

Example 4:
:   Same as the above in Arma 3 but without second [hint](hint "hint") displayed:  

    [![HintC array.jpg](/wikidata/images/thumb/1/10/HintC_array.jpg/400px-HintC_array.jpg)](offline_stub)

    "Instructions" hintC [
    "Press W to move forward.",
    "Press S to move backwards.",
    "Use the mouse to turn right or left.",
    "Press V for weapon sights."
    ];
    hintC_EH [=](a___b) <findDisplay> 72 <displayAddEventHandler> ["Unload", {
    [_this](Magic_Variables#this) <spawn> {
    [_this](Magic_Variables#this) <select> 0 <displayRemoveEventHandler> ["Unload", hintC_EH];
    <hintSilent> "";
    };
    }];

Example 5:
:   <private> _separator [=](a___b) <parseText> "<br/>------------------------<br/>";
    <private> _image [=](a___b) "\ca\ui\textures\aus_flag.paa";
    <private> _message [=](a___b) <composeText> [<image> _image, "Heading Text", _separator, "Content"];
    "" hintC _message;

### Additional Information

See also:
:   [hint](hint "hint") [hintCadet](hintCadet "hintCadet") [hintSilent](hintSilent "hintSilent") [BIS_fnc_guiMessage](BIS_fnc_guiMessage "BIS fnc guiMessage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hintC&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on Jul 31, 2006 - 18:18 (UTC)
:   This command must be executed after mission start. If you place it into init.sqs or init field of some unit, it will not work. Just add a little delay (~0.001) and the place the command.

[Worldeater](offline_stub "User:Worldeater") - [c](offline_stub "Special:Contributions/Worldeater")
:   Posted on May 15, 2009 - 23:42 (UTC)
:   To display multiple messages after another you have to add a small delay in between. Otherwise only the first message will be displayed.

    hintC "foo"; <sleep> 0.1; hintC "bar"

    Without a [sleep](sleep "sleep") statement hintC will not suspend the script it has been called from.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 19, 2015 - 09:52 (UTC)
:   "Titled" hintC uses display #72 while "untitled" one uses display #57. If you are trying examples in Arma 3 debug console, add a little delay like this:

    0 <spawn> { <sleep> 0.5; /* your example code goes here*/ };

    or no hintC will be displayed.

Retrieved from "<https://community.bistudio.com/wiki?title=hintC&oldid=369068>"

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
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Command Group: Structured Text](offline_stub "Category:Command Group: Structured Text")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")