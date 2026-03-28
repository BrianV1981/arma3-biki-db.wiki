From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

**Remote Control** allows a player (remote-controller) to take control of another unit (drone, or remote-controlled) that is different from the [local](local "local") [player](player "player") unit.

* only a [human player](isPlayer "isPlayer") can remote-control another unit.
* players cannot remote-control other players.
* only one unit can be controlled at the same time; remote control has to be terminated before controlling another unit.
* when a player takes control of a unit that is controlled by another player, the unit is transferred to the new owner and the previous player control is terminated.

The remote control is handled [locally](local "local"), which is why it is important that all arguments for [remoteControl](remoteControl "remoteControl"), [remoteControlled](remoteControlled "remoteControlled") and [isRemoteControlling](isRemoteControlling "isRemoteControlling") commands are [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") local.
Exception is [remoteControl](remoteControl "remoteControl")'s *target* argument, for which locality [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting") does not matter, in which case the unit will be moved to the controlling player machine's locality.
When the player is controlling the unit, the unit is [local](local "local") to player.

## How To

### Take Control

Executing [remoteControl](remoteControl "remoteControl") transfers the movement control. In order to take full control, the camera also has to be transferred - using [switchCamera](switchCamera "switchCamera") and ideally *before* [remoteControl](remoteControl "remoteControl") usage;
the point of view and the firing control are then transferred.
In some cases [remoteControl](remoteControl "remoteControl") is enough and the [cameraOn](cameraOn "cameraOn") transfer happens automatically.

otherUnit <switchCamera> "INTERNAL";
<player> <remoteControl> otherUnit;

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Obtain Remote Control Information

The [remoteControlled](remoteControlled "remoteControlled") command works for both cases and can return either the player controlling the provided UAV or the UAV controlled by the provided player, depending on the argument used.

ⓘ

Before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") and [remoteControlled](remoteControlled "remoteControlled"), see [remoteControl](remoteControl "remoteControl") examples for a workaround.

#### Get the Remote Controller

<private> _drone [=](a___b) <remoteControlled> <player>;

#### Get the Remote Controlled Unit

<private> _player [=](a___b) <remoteControlled> _drone;

### Ensure Proper Disconnection

Remote Control termination can automatically transfer the camera back to the player but might need to be forced in some cases.

When player controls a unit and the unit dies, the control stays with that unit.
After a short time, the dead unit is removed from its group.
This will make [remoteControlled](remoteControlled "remoteControlled") on this unit return [objNull](objNull "objNull"), but [isRemoteControlling](isRemoteControlling "isRemoteControlling") for the controlling player will still return [true](true "true") and the player will remain stuck in remote control mode.
To exit this mode, the following can be used:

<player> <remoteControl> <objNull>;
<switchCamera> <player>; // if needed
// remote control can also be terminated when only the drone is known
<objNull> <remoteControl> _drone;

## See Also

* [Multiplayer Scripting - Locality](Multiplayer_Scripting#Locality "Multiplayer Scripting")
* [local](local "local")
* [Command Group: Remote Control](offline_stub "Category:Command Group: Remote Control")

Retrieved from "<https://community.bistudio.com/wiki?title=Remote_Control_Tutorial&oldid=347150>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")