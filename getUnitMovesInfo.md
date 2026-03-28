From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns various information about the unit moves (primary animation) and gestures (masked animation)

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   getUnitMovesInfo unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") format:

    * 0 - moveProgress: [Number](Number "Number") - move progress in range 0-1
    * 1 - moveTime: [Number](Number "Number") - move elapsed time (move progress * move duration)
    * 2 - moveDuration: [Number](Number "Number") - move duration in seconds
    * 3 - moveFactor: [Number](Number "Number") - move blend factor
    * 4 - rtmStep: [Vector3D](Vector3D "Vector3D") - rtm step (how many meters the unit will move after finishing the animation)
    * 5 - gestureProgress: [Number](Number "Number") - gesture progress in range 0-1
    * 6 - gestureTime: [Number](Number "Number") - gesture elapsed time (gesture progress * gesture duration)
    * 7 - gestureDuration: [Number](Number "Number") - gesture duration in seconds
    * 8 - gestureFactor: [Number](Number "Number") - gesture blend factor

### Alternative Syntax

Syntax:
:   unit getUnitMovesInfo index

Parameters:
:   unit: [Object](Object "Object")
:   index: [Number](Number "Number") - index of property from the main syntax

Return Value:
:   [Anything](Anything "Anything") - Value of the requested property, or [Nothing](Nothing "Nothing") if index is invalid. See the main syntax.

### Examples

Example 1:
:   // Getting the move velocity of the animation
    <private> _animInfo [=](a___b) getUnitMovesInfo <player>;
    // velocity = displacement / time
    <private> _animVelocity [=](a___b) _animInfo [#](a_hash_b) 4 <vectorMultiply> -1 [/](a___b) _animInfo [#](a_hash_b) 2; // -1 is because man model is reversed
    // so the rtm animation moves "backwards"

Example 2:
:   getUnitMovesInfo <player> <params> [
    "_moveProgress",
    "_moveTime",
    "_moveDuration",
    "_moveFactor",
    "_rtmStep",
    "_gestureProgress",
    "_gestureTime",
    "_gestureDuration",
    "_gestureFactor"
    ];

### Additional Information

See also:
:   [switchMove](switchMove "switchMove") [switchGesture](switchGesture "switchGesture") [moveTime](moveTime "moveTime") [gestureState](gestureState "gestureState") [animationState](animationState "animationState")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getUnitMovesInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getUnitMovesInfo&oldid=378161>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")