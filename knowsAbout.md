From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Checks if a group or a side knows about target.

    * Enemy knowledge is instantly shared among the group units
    * Units in the same group always perfectly know about each others
    * AI knowledge cannot check beyond current [viewDistance](viewDistance "viewDistance") and it resets to zero as soon as the target's distance is over it  
      Note: neither fog nor daylight affect this behaviour
    * Losing sight of a target for more than 120 seconds resets its knowsAbout to zero as well
    * **Magic number** is the value that must be reached for a unit to shoot at an enemy (used by "Detected by" triggers as well):

    :   |  |  |  |  |  |  |  |
        | --- | --- | --- | --- | --- | --- | --- |
        | Game | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.46") [1.46](offline_stub "Category:Introduced with Operation Flashpoint version 1.46") | [ofpr version.gif](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.96") [1.96](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.96 (page does not exist)") | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.18") [1.18](offline_stub "Category:Introduced with Armed Assault version 1.18 (page does not exist)") | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.11") [1.11](offline_stub "Category:Introduced with Arma 2 version 1.11 (page does not exist)") | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82") |
        | Magic value | 0.7 | 0.105 | ? | ? | ? | ? |

Multiplayer:
:   *who* **must** be local, while *target* can be remote.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Sides](offline_stub "Category:Command Group: Sides")

### Syntax

Syntax:
:   who knowsAbout target

Parameters:
:   who: [Object](Object "Object"), [Group](Group "Group") or [Side](Side "Side") - if a unit, unit's [group](group "group") is considered; if a vehicle, vehicle commander's [group](group "group") is used.
:   target: [Object](Object "Object")

Return Value:
:   [Number](Number "Number") - in range of 0..4, where 4 is maximum knowledge.

### Examples

Example 1:
:   _knowledge [=](a___b) <player> knowsAbout _target;

Example 2:
:   _knowledge [=](a___b) (<group> <player>) knowsAbout _target;

Example 3:
:   _knowledge [=](a___b) (<side> <player>) knowsAbout _target;

### Additional Information

See also:
:   [nearTargets](nearTargets "nearTargets") [reveal](reveal "reveal") [getHideFrom](getHideFrom "getHideFrom") [targetKnowledge](targetKnowledge "targetKnowledge") [targetsAggregate](targetsAggregate "targetsAggregate") [targetsQuery](targetsQuery "targetsQuery") [forgetTarget](forgetTarget "forgetTarget")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=knowsAbout&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 10:55 (UTC)
:   [![ofpr version.gif](/wikidata/images/f/fe/ofpr_version.gif)](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.91") [1.91](offline_stub "Category:Introduced with Operation Flashpoint: Resistance version 1.91 (page does not exist)")

    * As soon as An AI unit gets hit with a bullet his knowsAbout level for the unit that shot him will instantly jump to 1.5, even if the shooter is 1000m away.  
      Vice versa is also true. If An AI soldier's knowsAbout level for an enemy is 0.7 and the soldier fires and hits the enemy, his knowsAbout level about the enemy will instantly jump to 1.5.
    * Some editors have found, whilst using this command over the years, that the following characteristics have cropped up:
      + AI enemies have a very limited amount of peripheral vision, it is not nearly as good as a human player's. A target must be in front of the unit for him to be noticed, so if you sprint right behind an enemy, this value doesn't increase.
      + Depending on the unit's skill level, it can take a little time for the unit to notice a target. So if you run right past a unit, this value might not increase.
      + Bushes between the unit and the target seem to have little effect on this value, and trees definitely have no effect. You may be in a forest and can't see the unit, but he can see you.

[Bdfy](offline_stub "User:Bdfy") - [c](offline_stub "Special:Contributions/Bdfy")
:   Posted on Jan 16, 2007 - 16:25 (UTC)
:   the magic knowsAbout number is 0.105 It's not that simple. Maybe true for infantry but not all vehicles:  
    [Reveal](reveal "reveal") command sets knowsAbout to 1, but planes still won't fire at soldiers on the ground.
    There's only one known way to pass through this - designate target with another fake infantry unit near the target.
    As soon as this fake unit see the target knowsAbout lifts up to 2.5-4 and even single enemy soldiers are attacked from the air (of course if plane has suitable munition :))

[Kju](offline_stub "User:Kju") - [c](offline_stub "Special:Contributions/Kju")
:   Posted on Jun 14, 2012 - 10:01 (UTC)
:   According to **[Suma](offline_stub "User:Suma")**:  
    All friendly units within a view distance to each unit [are revealed (to the player? or each friendly?)] on the mission start.
    The code is half broken, as it does not make the units known, it only sets the "accuracy" value for them.  
    Note: This is not affecting enemy units at all.

[Helling3r](offline_stub "User:Helling3r") - [c](offline_stub "Special:Contributions/Helling3r")
:   Posted on Mar 27, 2013 - 23:25 (UTC)
:   [![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") infantry tests:
    It is still true that the command returns values between 0 (lowest) and 4 (most). Freshly Spotted units will have at least 1.5, slowly decreasing when the target disappeared.
    The following table shows my test results on a clear day in Takistan using the Vector. Please note that the returned values vary considerably depending on weather and time. Moonlight however seems to not have any considerable effect.

    |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | 12:00, sunlight, clear sky  | Distance | knowsAbout | | --- | --- | | 1530 | 1.5 | | 1370 | 1.5 | | 1250 | 1.5 | | 1135 | 1.5 | | 1055 | 1.52 | | 1022 | 1.64 | | 990 | 1.74 | | 833 | 2.5 | | 720 | 3.37 | | 600 | 3.81 | | 505 | 3.86 | | 400 | 3.92 | | 380 | 4 | | 365 | 4 | | 21:00, bright half moon, clear sky  | Distance | knowsAbout | | --- | --- | | 285 | 1.5 | | 120 | 1.5 | | 88 | 1.89 | | 75 | 2.3 | | 61 | 3.9 | | 23:00, pitch black, clear sky, NVG on  | Distance | knowsAbout | | --- | --- | | 600 | 1.5 | | 487 | 1.5 | | 390 | 1.5 | | 289 | 2.22 | | 278 | 2.4 | |

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jun 03, 2018 - 10:46 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82") knowsAbout tests, player moving towards enemy AI, facing each other:

    Tests executed in VR, default date (2035-05-28), with AI [behaviour](behaviour "behaviour") "AWARE"

    | Daytime | AI equipment | AI skill and rank | player stance and speed | player outfit | first detection distance | first detection value | max detection (4) |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | Standing, running | B_Soldier_F | 245.663 | 0.148076 | 132.863 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | Standing, running | **underwear only**, rifle | 246.815 | 1.19377 | 132.9 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | Standing, running | B_Soldier_F, **no uniform** | 241.885 | 1.24 | 132.56 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | Standing, running | **B_Sniper_F** | 156.715 | 2.95534 | 133.019 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | **Lying down, running** | B_Soldier_F | 105.401 | 4 | 105.401 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | **Crouching, running** | B_Soldier_F | 193.232 | 1.94615 | 134.556 |
    | 13:37 | Katiba + ACO (Green) | 0.5 - private | **Standing, sprinting** | B_Soldier_F | 235.001 | 1.3146 | 134.445 |
    | 13:37 | Katiba + ACO (Green) | **0.2 - private** | Standing, running | B_Soldier_F | 214 | 0.166763 | 124.553 |
    | 13:37 | Katiba + ACO (Green) | **1.0 - private** | Standing, running | B_Soldier_F | 293.065 | 1.11004 | *140.088* |
    | 13:37 | Katiba + ACO (Green) | **0.5 - colonel** | Standing, running | B_Soldier_F | 245.641 | 1.20426 | 132.113 |
    | 13:37 | **no weapon** | 0.5 - private | Standing, running | B_Soldier_F | 421.959 | 0.283476 | 109.274 |
    | 13:37 | **Katiba + LRPS** | 0.5 - private | Standing, running | B_Soldier_F | 244.962 | 4 | 244.962 |
    | **20:00** | Katiba + ACO (Green) | 0.5 - private | Standing, running | B_Soldier_F | 132.089 | 0.62443 | 49.4895 |
    | **20:00** | **Katiba + ACO (Green), no NVG** | 0.5 - private | Standing, running | B_Soldier_F | 10.6837 | 4 | 10.6837 |

    Code used (click on "Expand" to the right):

    <player> <allowDamage> <false>;
    <player> <enableFatigue> <false>;
    <player> <setPosATL> [0,0,0];
    <player> <setDir> 0;
    unit <setPosATL> [0,500,0];
    unit <setDir> 180;
    <waitUntil> { <speed> <player> [>](a_greater_b) 0 };
    [unit, <player>] <spawn> {
    <params> ["_unit1", "_unit2"];
    <private> [_time](Magic_Variables#time) [=](a___b) <time>;
    <private> _knowsAboutData [=](a___b) [
    <format> ["world = %1\ndate = %2\nanim = %3\nweapon/scope = %4/%5\nskill/rank = %6/%7\nplayerType = %8",
    <worldName>,
    <date>,
    <animationState> <player>,
    <primaryWeapon> _unit1,
    (_unit1 <weaponAccessories> <primaryWeapon> _unit1) <select> 2,
    <skill> _unit1,
    <rank> _unit1,
    <typeOf> _unit2
    ]
    ];
    <private> "_knowsAbout";
    <private> "_entry";
    <while> { <alive> _unit1 [&&](a____b) <alive> _unit2 } <do>
    {
    _knowsAbout [=](a___b) _unit1 knowsAbout _unit2;
    _entry [=](a___b) [_unit1 <distance> _unit2, _knowsAbout];
    _knowsAboutData <pushBack> _entry;
    <systemChat> <format> ["time: %1 - %2", <round> (<time> <-> [_time](Magic_Variables#time)), _entry];
    <copyToClipboard> <str> _knowsAboutData;
    <sleep> 1;
    };
    };

[ComradeCheekiBreeki](offline_stub "User:ComradeCheekiBreeki") - [c](offline_stub "Special:Contributions/ComradeCheekiBreeki")
:   Posted on Sep 01, 2021 - 04:16 (UTC)
:   As of at least [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04"), all sides appear to always perfectly know about props (knowsAbout of 4) unless they are beyond max view distance. Direction of the observer, distance between observer and object (excluding those which are beyond the max view distance) and amount of obstructions between them do not seem to affect it. However, there is a short ~0.5 second delay after mission start before units perfectly know about props.  
      
    In addition, props appear to always have a knowsAbout value of 0 regardless of side or other object checked, including other props.

Retrieved from "<https://community.bistudio.com/wiki?title=knowsAbout&oldid=347557>"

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
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")