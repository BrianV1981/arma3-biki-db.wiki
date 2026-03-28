From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   When used on a person, a smooth transition to the given action will be initiated, but all previous playAction are discarded.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    For Arma 3 actions, see [playAction/actions](playAction_actions "playAction/actions").

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   soldier playActionNow action

Parameters:
:   soldier: [Object](Object "Object")
:   action: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   soldierOne playActionNow "SitDown";

Example 2:
:   rabbitTwo playActionNow "WalkF";

### Additional Information

See also:
:   [playAction](playAction "playAction") [switchAction](switchAction "switchAction") [playMove](playMove "playMove") [playMoveNow](playMoveNow "playMoveNow") [switchMove](switchMove "switchMove")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playActionNow&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Wolfrug](offline_stub "User:Wolfrug") - [c](offline_stub "Special:Contributions/Wolfrug")
:   Posted on Oct 12, 2010 - 09:41 (UTC)
:   Some other possible playactions:

    * "walkF" - walk forward
    * "walkB" - walk backwards
    * "walkR" - strafe right
    * "walkL" - strafe left
    * "grabDrag" - initiate First Aid dragging animation
    * "stopDrag" - stop First Aid dragging animation
    * "reloadMagazine" - reload the current magazine
    * "gestureFreeze" - hand signal "Freeze"
    * "gestureGo"
    * "gestureCover"
    * "gestureAttack"
    * "gestureCeaseFire"
    * "gestureFollow"
    * "gestureUp"
    * "gestureAdvance"
    * "gesturePoint"

    Note that playAction works regardless of stance (rifle up, down, crouched, prone).

[h -](offline_stub "User:H -") - [c](offline_stub "Special:Contributions/h -")
:   Posted on Sep 05, 2023 - 07:36 (UTC)
:   Playing a gesture with playActionNow while a soldier held weapon is deployed on something will 'undeploy' the weapon.
    Using [playAction](playAction "playAction") doesn't.

Retrieved from "<https://community.bistudio.com/wiki?title=playActionNow&oldid=364763>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")