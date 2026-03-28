From Bohemia Interactive Community

Category: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

For the Arma 3 documentation see [Arma 3: High Command](Arma_3__High_Command "Arma 3: High Command").

## Setup

### Paths

Editor:

```
Modules (F7) > High Command - Commander
Modules (F7) > High Command - Subordinate
```

Data:

```
ca\modules\hc
```

### Placement

For every new commander, place "High Command - Commander" game logic on map and synchronize it (`F5`) with the commander.

* If you won't add any subordinates, all units on commander's side will be automatically added under his command.
* If you create at least one subordinate ("High Command - Subordinate" game logic) and link it to Commander logic, automatic assigning will be turned off and all groups linked to Subordinate logic will be added instead.
* Linking more subordinate logics to Commander logic will add groups to differently colored subgroups.
* Once in game, press `Ctrl` + `Space` to change to the Higher Command Interface (See the training mission "High Command" for more information on usage)

[![Hc layout.jpg](/wikidata/images/thumb/e/e4/Hc_layout.jpg/500px-Hc_layout.jpg)](offline_stub)

Every "High Command - Commander" logic is named 'BIS_HC_#', where # is ID starting from 0.

### Add a Group

HCO <hcSetGroup> [_group, ""];

**Where:**

* HCO - [Person](Object#Person "Object"), is the Commander man
* _group - [Group](Group "Group"), the group which you want to add
* Example:

  <player> <hcSetGroup> [Razor_team, ""];

## Optional Parameters

* **radios = <array>;** - Radio channels reserved for radio triggered waypoints.

:   :   Example:

        BIS_HC_1 <setVariable> ["radios", [1,2,3,4,5,6,7,8,9,0]];
    :   Default value: [] - no channel reserved

* **ChainOfCommand = <boolean>;** - Enables proper Chain of Command structure (subordinate High Commanders will pass orders below). *Available since version 1.01*.

:   :   Example:

        BIS_HC_0 <setVariable> ["chainofcommand", <true>];
    :   Default value: [false](false "false") (turned off by default for better performance)

## Multiplayer Notes

1. As of Arma 2 v1.07 and Arma 2: Operation Arrowhead v1.55, in multiplayer the High Command module will only work with group leaders which are synchronized with the high command modules as specified above.  
    If someone joins a mission in a group and is not the group leader which the module is sync'd to, the commander will not be able to issue commands to the group even if there are active players in the group, in game.  
    — [GeneralCarver](offline_stub "User:GeneralCarver") 2010-11-27
2. Is 100% AI compatible.

## See Also

* [Command Group: High Command](offline_stub "Category:Command Group: High Command")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_High_Command&oldid=370536>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")