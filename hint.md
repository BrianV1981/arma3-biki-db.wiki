From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Outputs a hint message to the right of the screen (left of the screen in Operation Flashpoint) with a sound (except in Armed Assault).
    To split message in multiple lines either use [Structured Text](Structured_Text "Structured Text") or \n (in lower case).

    [![Armed Assault](/wikidata/images/thumb/e/ef/Logo_A1_black.png/48px-Logo_A1_black.png)](offline_stub "Armed Assault")

    Armed Assault hints are silent. For later titles, see [hintSilent](hintSilent "hintSilent").

Problems:
:   [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") Hint messages that exceed the screen may lead to crashes.  
    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") The game would not crash but suffer FPS drop / temporary freezing.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")[Structured Text](offline_stub "Category:Command Group: Structured Text")[Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   hint message

Parameters:
:   message: [String](String "String") or [Structured Text](Structured_Text "Structured Text") - the message to display.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // outputs the following:
    // Press W to move forward.
    // Press S to move backwards.
    hint "Press W to move forward.\nPress S to move backwards."

Example 2:
:   hint <format> ["Hello, %1!", <name> <player>];

Example 3:
:   hint <str> <count> <allPlayers>;
    <sleep> 10;
    <hintSilent> ""; // hides the previous hint display

Example 4:
:   hint <parseText> "<t size='2.0'>Large text</t>"; // displays text twice as large as the default one

Example 5:
:   _txt [=](a___b) <text> "Red text, right align";
    _txt <setAttributes> ["color", "#FF0000", "align", "right"];
    hint <composeText> [_txt];

### Additional Information

See also:
:   [hintC](hintC "hintC") [hintCadet](hintCadet "hintCadet") [hintSilent](hintSilent "hintSilent") [diag_log](diag_log "diag log")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Oct 20, 2014 - 19:27 (UTC)
:   Be careful when using hints to visualize the effects of commands using the Debug Console. Hint can accept an undefined variable and neither the error nor the hint is shown, the command simply fails. Also notice how the hint command should be hint <str> _i;:

    <for> "_i" <from> 0 <to> 50 <do>
    {
    hint _i;
    };

    **tested in A3 1.32.127785**  
      
    In a script, an "undefined variable" error will be shown as expected.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Oct 21, 2014 - 23:07 (UTC)
:   Contrary to previous games, Arma 3 will happily display hints that far exceed screen space.  
    However, as hints get longer, FPS suffers tremendously.  
    **tested in Debug Console, A3 1.32.127785 with the following:**

    hint <str> ((<nearestObjects> [<player>, ["BUILDING"], 100]) <-> [<player>]); 0 <spawn> { <sleep> 5; <systemChat> <str> <diag_fps>; };
    <sleep> 10;
    hint <str> ((<nearestObjects> [<player>, ["BUILDING"], 1000]) <-> [<player>]); 0 <spawn> { <sleep> 5; <systemChat> <str> <diag_fps>; };

    Results were: **59.7015** and **5.17297**, respectively. Drawing a hint even longer than this, such as [nearestObjects](nearestObjects "nearestObjects") with a radius of 10,000 or 100,000 reduces your FPS so much Arma 3 **appears** to crash, though it doesn't.  
      
    Unrelated: Hints will stay on screen for 30 seconds, then fade away over the course of 5 seconds. **Tested with: A3 1.32.127785**

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Feb 17, 2015 - 23:14 (UTC)
:   An open dialog will pause the 30-second hint fade timer.
    **(A3 1.38.128937)**

[Feint](offline_stub "User:Feint") - [c](offline_stub "Special:Contributions/Feint")
:   Posted on Mar 25, 2017 - 20:47 (UTC)
:   The hint sound is audible only when you have the music volume turned up above 0 in the audio settings.
    Otherwise, it seems to act the same as [hintSilent](hintSilent "hintSilent").  
      
    This is important because if you are running a hint that fires at 30 fps or more, the hint will slow down machines that have the music volume turned up but won't slow down machines that have the music volume turned off.  
      
    Best practice is to use hint for an alert to the player and use [hintSilent](hintSilent "hintSilent") for a makeshift display of data to the player that is updated fairly often.

Retrieved from "<https://community.bistudio.com/wiki?title=hint&oldid=376426>"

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