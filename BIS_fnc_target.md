From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/6/65/A3_BIS_fnc_target.jpg/300px-A3_BIS_fnc_target.jpg)](offline_stub)

    Target Board display

    Handles the shooting targets in the Bootcamp DLC, statistics, animation, etc. (targets such as TargetBootcampHuman_f)

    Action/Parameter Table

    | Action ([String](String "String")) | Parameters ([Array](Array "Array")) arguments |
    | --- | --- |
    | **initialize** Initializes the target and sets it to the "up" position | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **terminate** Doesn't do anything | N/A |
    | **animate** Animate the object to the given position ("up" or "down") | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * position: [String](String "String") - "up" or "down" (default) |
    | **getAnimationPhase**  **Return Value:** [Number](Number "Number") - 0 (up) or 1 (down) depending on current state | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **getAnimationPhaseString**  **Return Value:** [String](String "String") - "up" or "down" depending on current state | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **getAnimatedSelection**  **Return Value:** [String](String "String") - the name of the "animatedSelection" from object config | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **hit** Handles the hit event to animate the target down and up again | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * unit: [Object](Object "Object") - Unit which shot the target * damage: [Number](Number "Number") - Amount of damage done to the target |
    | **hitPart** Handles the hit event and stores the data | * partsList: [Array](Array "Array") - Contains list of all parts which got hit (see [HitPart EH](Arma_3__Event_Handlers#HitPart "Arma 3: Event Handlers") format) to format [target, shooter]:   + target: [Object](Object "Object") - Target object of type 'TargetBootcamp_base_F'   + shooter: [Object](Object "Object") - Unit which shot the target |
    | **getShooterDataIndex**  **Return Value:** [Number](Number "Number") - index from Shooter Data for specific unit | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target |
    | **getShooterData**  **Return Value:** [Array](Array "Array") - all data from Shooter Data for specific unit  Format: [["uid", ""], ["name", ""], ["shots", [[["time", 0], ["distance", 0], ["weapon", ""], ["direct", 0]]]]] | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target |
    | **setShooterData** Set Shooter Data for specific unit | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target * data: [Array](Array "Array") - Shooter Data |
    | **getShotsData**  **Return Value:** [Array](Array "Array") - Shots Data for specific unit | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target |
    | **getShotsDataFromTargets**  **Return Value:** [Number](Number "Number") - total amount of shots hit | * targets: [Array](Array "Array") of [Object](Object "Object") - List of target objects of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target |
    | **getShotsDataWithFilter**  **Return Value:** [Array](Array "Array") - Shot Data after custom filter | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target * filter: [String](String "String") - One of "time", "distance", "weapon" or "direct" * code: [Code](Code "Code") - Custom code to validate the shot. _this is the value of filtered data |
    | **setShotsData** Set Shots Data for specific unit | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target * data: [Array](Array "Array") - Shots Data |
    | **getShootersData**  **Return Value:** [Array](Array "Array") - full Shooters Data | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **setShootersData** Set full Shooters Data | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * data: [Array](Array "Array") - Shooter Data |
    | **resetShootersData** Remove all data from Shooters Data array | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **getShooterTemplate**  **Return Value:** [Array](Array "Array") - template for Shooter Data | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * uid: [String](String "String") - Player UID of unit who shot the target |
    | **getShotTemplate**  **Return Value:** [Array](Array "Array") - template for Shot Data (see [HitPart EH](Arma_3__Event_Handlers#HitPart "Arma 3: Event Handlers") format) | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * shooter: [Object](Object "Object") - Unit who shot the target * projectile: [Object](Object "Object") - ("_bullet" not used) * position: [Array](Array "Array") format [Position](Position "Position") - ("_position" not used) * velocity: [Array](Array "Array") - ("_velocity" not used) * selection: [Array](Array "Array") - ("_selection" not used) * ammo: [Array](Array "Array") - ("_ammo" not used) * vector: [Array](Array "Array") - ("_direction" not used) * radius: [Array](Array "Array") - ("_radius" not used) * surfaceType: [String](String "String") - ("_surface" not used) * isDirect: [Boolean](Boolean "Boolean") - [true](true "true") if object was directly hit, [false](false "false") if it was hit by indirect/splash damage. |
    | **getShooterByUid**  **Return Value:** [Object](Object "Object") - corresponding shooter unit | * uid: [String](String "String") - Player UID of unit who shot the target |
    | **uiOpen** Opens the Target Board display | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **uiOpenToAll** Opens the Target Board display for all connected players | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" |
    | **uiOnLoad** Triggered when display is opened (internal) | * display: [Display](Display "Display") |
    | **uiFillTable** Triggered when display is opened, fills UI with Shooters Data (internal) | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * control: [Control](Control "Control") - "_listBox" |
    | **uiFillTableRow** Triggered when display is opened, fills UI with Shooter Data (internal) | * target: [Object](Object "Object") - Target object of type "TargetBootcamp_base_F" * control: [Control](Control "Control") - "_listBox" * data: [Array](Array "Array") - Shooter Data |

Execution:
:   [call](call "call")

Groups:
:   [Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [action, parameters] call BIS_fnc_target

Parameters:
:   action: [String](String "String")
:   parameters: [Array](Array "Array")

Return Value:
:   See [above table](#Description)

### Examples

Example 1:
:   // open the Score Board
    ["uiOpen", [myTarget]] <call> BIS_fnc_target;

Example 2:
:   // open the Score Board for all players in MP
    ["uiOpenToAll", [myTarget]] <call> BIS_fnc_target;

Example 3:
:   // clear all data from Score Board
    ["resetShootersData", [myTarget]] <call> BIS_fnc_target;

### Additional Information

See also:
:   [doTarget](doTarget "doTarget")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_target&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_target&oldid=337301>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")