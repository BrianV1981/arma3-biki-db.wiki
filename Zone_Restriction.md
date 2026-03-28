From Bohemia Interactive Community

(Redirected from [Zone Restriction](index "Zone Restriction"))  

Category: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

**Zone Restriction (Zora)** module defines a kill zone around the playable one to avoid player(s) to flee from the battlefield.
This only works for player unit.  
A border is created where enemy patrols can be spawned, hunting the player while in this danger zone.

## Initialization

### Paths

Editor:

```
Modules (F7) > Zone Restriction
```

Data:

```
ca\modules\zora
```

### Editor setup

1. Insert sensor(s) named BIS_Zora_x - x as a number, starting from 0, numbers must follow, e.g BIS_Zora_0, BIS_Zora_1, etc.

The sensors are used to define the combat area.

### Optional parameters for module init

Set variables in init of Zone Restriction module with desired values:

* **bordersize = <number>;** - set the border size, between the "normal" area and the immediate death area

:   :   Example: [this](Magic_Variables#this_2) setvariable ["bordersize", 250];
    :   Default value: 1000m

* **factionlist = <array>;** - list of factions that can patrol in the border

:   :   Example: [this](Magic_Variables#this_2) setvariable ["factionlist", ["USMC", "CDF", "GUE"]];
    :   Default value: ["GUE"]

* **maxgroups = <number>;** - maximum number of groups at once chasing players in the border

:   :   Example: [this](Magic_Variables#this_2) setvariable ["maxgroups", 8];
    :   Default value: 3 ; minimum 1, else, will be reset to default

* **debug = <bool>;** - show restricted zone by markers on map, and patrols going after players in the border

:   :   Example: [this](Magic_Variables#this_2) <setVariable> ["debug", <true>];
    :   Default value: false

Set global variables with desired values:

* **BIS_Zora_Pause = <bool>;** - pause the detection

:   :   Example: BIS_Zora_Pause [=](a___b) <true>;
    :   Default value: false

## Behaviour

* Patrols will hunt down players in border given the formula [posx <-> 50 [+](_) (<random> 100), posy <-> 50 [+](_) (<random> 100), 0]
* Patrols will retreat after some time if the player left the border (either killed or gone back in safe zone)
* Patrols will disappear (instantly) once defeated / retreated

* You will have to place on the map at least one unit of the faction you will create with this module, or [setFriend](setFriend "setFriend") their side, so the created patrols attack their enemies

### Known bugs

* Disembarking from a vehicle you embarked in the border will make you killed as if you left the combat area (even if disembarking in safe zone)
* Disembarking from a vehicle you started in will make you killed as if you left the combat area

A quick fix-up (you will be able to travel everywhere in a vehicle, but will get shot if you disembark / will get hunted down if in border) :

// anti Zora bug
<while> { <true> } <do>
{
<if> ({ <vehicle> [_x](Magic_Variables#x) [!=](a____b) [_x](Magic_Variables#x) } <count> <units> <group> <player> [==](a____b) 0) <then> { BIS_Zora_Pause [=](a___b) <false> };
<waitUntil> { { <vehicle> [_x](Magic_Variables#x) [!=](a____b) [_x](Magic_Variables#x) } <count> <units> <group> <player> [>](a_greater_b) 0 };
BIS_Zora_Pause [=](a___b) <true>;
<waitUntil> { { <vehicle> [_x](Magic_Variables#x) [!=](a____b) [_x](Magic_Variables#x) } <count> <units> <group> <player> [==](a____b) 0 };
<sleep> 1;
};

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Zone_Restriction_Module&oldid=329488>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")