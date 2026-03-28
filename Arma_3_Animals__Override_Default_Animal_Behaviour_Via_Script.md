From Bohemia Interactive Community

(Redirected from [Arma 3 Animals: Override Default Animal Behaviour Via Script](index "Arma 3 Animals: Override Default Animal Behaviour Via Script"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")

Animals in Arma 3 roam freely according to their [FSM](FSM "FSM"); they autonomously walk, stop, eat, flee etc.
In order to control them fully you will need to override their default behaviour and manually guide them, all with a bit of scripting.

## Animal Creation

Animal classnames can be found on the [Arma 3: CfgVehicles Animals](Arma_3__CfgVehicles_Animals "Arma 3: CfgVehicles Animals") page.

### createAgent Command

Spawning animals via [createAgent](createAgent "createAgent") is the best way how to have control over them in your mission.  
An **agent** is a "light AI" that doesn't have all the abilities/intelligence of a "normal" AI unit created via [createUnit](createUnit "createUnit");
therefore, they **cannot** be controlled via commands such as [doMove](doMove "doMove") and [doStop](doStop "doStop"). However, low-level commands such as [moveTo](moveTo "moveTo") or [setDestination](setDestination "setDestination") will work.

For a basic example see [Example script](#Example_script).

[![](/wikidata/images/thumb/f/fa/arma3_animals_module_in_menu.png/175px-arma3_animals_module_in_menu.png)](offline_stub)

Animals Module location

### Animals Module

The Animals module can be found in [Eden Editor](offline_stub "Category:Eden Editor") in the Modules page (`F5`), under the Sites category.

Insert the module in editor, set the desired parameters and you have animals in your mission.  
Spawned animals will be for mission decoration purpose instead of heavily-scripted behaviour.

## Disable animal's scripted behaviour

You can disable [animal's scripted behaviour](BIS_fnc_animalBehaviour "BIS fnc animalBehaviour") using the following:

_animal <setVariable> ["BIS_fnc_animalBehaviour_disable", <true>];

## Animations

Animations can be played using [playMove](playMove "playMove"), [playMoveNow](playMoveNow "playMoveNow") or [switchMove](switchMove "switchMove"). Their names are quite self-explanatory.

⚠

Animals will remain in the same animation cycle until manually changed!

### Dog

_dog <playMove> "Dog_Stop";
_dog <playMove> "Dog_Sit";
_dog <playMove> "Dog_Walk";
_dog <playMove> "Dog_Run";
_dog <playMove> "Dog_Sprint";
_dog <playMove> "Dog_Idle_Stop"; // wandering, default behaviour

Show all dog animations

* "Dog_Idle_Stop"
* "Dog_Idle_Walk"
* "Dog_Die"
* "Dog_Run"
* "Dog_Sprint"
* "Dog_Sit"
* "Dog_Stop"
* "Dog_Idle_01"
* "Dog_Idle_02"
* "Dog_Idle_03"
* "Dog_Idle_04"
* "Dog_Idle_05"
* "Dog_Idle_06"
* "Dog_Idle_07"
* "Dog_Idle_08"
* "Dog_Idle_09"
* "Dog_Idle_10"
* "Dog_Idle_Sit01"
* "Dog_Idle_Sit02"
* "Dog_Idle_Sit03"
* "Dog_Idle_Sit04"
* "Dog_Idle_Sit05"
* "Dog_Idle_Sit06"
* "Dog_Idle_Sit07"
* "Dog_Idle_Sit08"
* "Dog_Idle_Bark"
* "Dog_Idle_Growl"
* "Dog_Idle_Walk"
* "Dog_Idle_Run"
* "Dog_Idle_Sprint"
* "Dog_TurnL"
* "Dog_TurnR"

[↑ Back to spoiler's top](#bikisp69c1101b6a119)

### Sheep

_sheep <playMove> "Sheep_Stop";
_sheep <playMove> "Sheep_Walk";
_sheep <playMove> "Sheep_Run";
_sheep <playMove> "Sheep_Idle_Stop"; // wandering, default behaviour

### Goat

_goat <playMove> "Goat_Stop";
_goat <playMove> "Goat_Walk";
_goat <playMove> "Goat_Run";
_goat <playMove> "Goat_Idle_Stop"; // wandering, default behaviour

### Rabbit

_rabbit <playMove> "Rabbit_Stop";
_rabbit <playMove> "Rabbit_Hop";
_rabbit <playMove> "Rabbit_Idle_Stop"; // wandering, default behaviour

### Cockerel

_cock <playMove> "Cock_Stop";
_cock <playMove> "Cock_Walk";
_cock <playMove> "Cock_Run";
_cock <playMove> "Cock_Idle_Stop"; // wandering, default behaviour

### Hen

_hen <playMove> "Hen_Stop";
_hen <playMove> "Hen_Walk";
_hen <playMove> "Hen_Idle_Stop"; // wandering, default behaviour

### Snake

_snake <playMove> "Snakes_Stop";
_snake <playMove> "Snakes_Move";
_snake <playMove> "Snakes_Idle_Stop"; // wandering, default behaviour

## Examples

### Script

Simple example for a dog to follow the player:

// spawn dog
_dog [=](a___b) <createAgent> ["Fin_random_F", <getPosATL> <player>, [], 5, "NONE"];
// disable animal behaviour
_dog <setVariable> ["BIS_fnc_animalBehaviour_disable", <true>];
// following loop
[_dog] <spawn> {
<params> ["_dog"];
// force dog to sprint
_dog <playMove> "Dog_Sprint";
<while> { <sleep> 3; <alive> _dog } <do>
{
_dog <moveTo> <getPosATL> <player>;
};
};

See in action: [YouTube](https://www.youtube.com/watch?v=0X8oumNj9kc)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Animals:_Override_Default_Animal_Behaviour_Via_Script&oldid=370875>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")