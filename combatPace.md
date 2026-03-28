From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets or gets the combat pace for the local player. If the right-hand array is empty, the command will simply return the current combat pace mode without making any changes to combat pace.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   soldier combatPace [enable, duration]

Parameters:
:   soldier: [Object](Object "Object") - The local player unit.
:   enable: [Boolean](Boolean "Boolean") - (Optional, no default) Whether to enable or disable combat pace. This param is optional, i.e. the right-hand array can be completely empty (see [#Example 1](#Example_1)).
:   duration: [Scalar](Scalar "Scalar") - (Optional, default -1) Duration of combat pace in seconds (maximum 5 seconds). If duration < 0, combat pace will be toggled. If duration >= 0, short combat pace will be used. duration == 0 means use the default short combat pace duration in config, similar to when the player presses the fire button and weapon is raised. Note that the combat pace modes are mutually exclusive (enabling one disables the other)

Return Value:
:   [String](String "String") - previous combat pace. Possible values: "None", "Timer", "Toggle"

### Examples

Example 1:
:   <private> _isCombatPaceToggled [=](a___b) <player> combatPace [] [==](a____b) "Toggle"; // current combat pace is toggled

Example 2:
:   <private> _isInCombatPace [=](a___b) <player> combatPace [] [!=](a____b) "None"; // either using timer or toggled combat pace

Example 3:
:   <player> combatPace [<false>]; // disables combat pace (both short and toggle)

Example 4:
:   <player> combatPace [<true>]; // enables combat pace toggle and disables timer mode

Example 5:
:   <player> combatPace [<true>, 1]; // disables combat pace toggle, enables timer mode for 1 second

Example 6:
:   <player> combatPace [<player> combatPace [] [!=](a____b) "Toggle"]; // toggle combat pace (enable<->disable)

### Additional Information

See also:
:   [forceWalk](forceWalk "forceWalk") [getSpeed](getSpeed "getSpeed") [isWalking](isWalking "isWalking") [isForcedWalk](isForcedWalk "isForcedWalk")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=combatPace&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=combatPace&oldid=378225>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")