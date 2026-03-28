From Bohemia Interactive Community

(Redirected from [BIS fnc miscanim](index "BIS fnc miscanim"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Setting up the animations with correct positions for object - choose correct performance. For ex. fixingTowingTractor (read the description).

    ⚠

    This function most likely doesn't work outside of Arma 2 and Arma 2: Operation Arrowhead.

Execution:
:   [call](call "call")

Groups:
:   [Scenes](offline_stub "Category:Function Group: Scenes")

### Syntax

Syntax:
:   [anim, person1, vehicle*, person2, isOnBoard, altitude, doMove*] call BIS_fnc_miscAnim

Parameters:
:   anim: [String](String "String") - **case-sensitive**, can be one of:

    * **"BagFenceSittingOn1"** - sitting on the bagfance - front
    * **"fixingHumwee1"** - fixing Hummwee - engine
    * **"fixingTowingTractor"** - fixing the right front wheel of towing tractor
    * **"heliChecking1"** - checking, assembling helicopter - thermal rocket silo - VENOM
    * **"heliChecking2"** - checking, assembling helicopter - ROTATEGUN
    * **"heliCleaning1"** - cleaning,checking, helicopter MH60 - cockpit outside
    * **"heliNavi1"** - navigating helicopter
    * **"lyingAlongVehicle1"** - lying near the vehicle - LEFT
    * **"lyingAlongVehicle1b"** - lying near the vehicle - RIGHT
    * **"sittingOnTheChair1"** - sitting on the foldChair (with geton from the RIGHT side)
    * **"sittingOnTheChair1L"** - sitting on the foldChair (with geton from the LEFT side)
    * **"sittingOnTheChair2"** - sitting-banded on the foldChair (with geton from the RIGHT side)
    * **"sittingOnTheChair3a"** - Sykes-like sitting
    * **"sittingOnTheChair3b"** - Rodriguez-like sitting
    * **"tableSittingOn1"** - sitting on the table - front
    * **"tableSupportTalking1"** - talking leaning on table - from front
    * **"tableSupportTalking2"** - talking leaning on table - from side
    * **"twoTalking1"** - pair talking in front of the vehicle 0 degrees
    * **"twoTalking1a"** - pair talking in front of the vehicle 0 degrees but pair is ROTATED
    * **"twoTalking2"** - pair talking in side of the vehicle 90 degrees
    * **"twoTalking3"** - pair talking in side of the vehicle 270 degrees
:   person1: [Object](Object "Object") - first actor
:   vehicle: [String](String "String") - reference object (chair, table, vehicle etc.). Only used for certain anims
:   person2: [Object](Object "Object") - (Optional, default *person1*) - second actor, if any
:   isOnBoard: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) is the unit on Arma 2 LHD (15m height)
:   altitude: [Number](Number "Number") - (Optional, default 0) custom altitude to use instead of 0 or 15m
:   doMove: [Anything](Anything "Anything") - (Optional, default [false](false "false")) nil to [setPos](setPos "setPos") unit, any value to make it move via
    [doMove](doMove "doMove") ([true](true "true") for readability)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["twoTalking1", unit1, myCar, unit2] <call> BIS_fnc_miscAnim;

### Additional Information

See also:
:   [playMove](playMove "playMove") [switchMove](switchMove "switchMove") [playAction](playAction "playAction")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_miscAnim&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_miscAnim&oldid=370878>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Scenes](offline_stub "Category:Function Group: Scenes")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")