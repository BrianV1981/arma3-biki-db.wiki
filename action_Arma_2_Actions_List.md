From Bohemia Interactive Community

(Redirected from [action/Arma 2 Actions List](index "action/Arma 2 Actions List"))  

Category: [Actions](offline_stub "Category:Actions")

See [ArmA Actions - Introduction](ArmA__Actions#Introduction "ArmA: Actions").

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

For Arma 3 actions see [Arma 3: Actions](Arma_3__Actions "Arma 3: Actions").

# General Syntax

***unit* [action](action "action") [*"actionType"*, *parameter(s)*]**

:   |  |  |
    | --- | --- |
    | *unit*: | [Object](Object#Unit "Object"). Can be any occupied [vehicle](Object#Vehicle "Object") or [person](Object#Person "Object") that is not in a vehicle or also a [Game Logic](Game_Logic "Game Logic"). |
    | *"actionType"*: | [String](String "String"). Not case sensitive. |
    | *parameter(s)*: | Various [data types](Data_Types "Data Types"), dependant on the action used. The number of required parameters depends on the action type. |

# Actions

## AutoHover

:   |  |  |
    | --- | --- |
    | **Description**: | Toggles auto-hovering on. Note that while the auto-hover status can be toggled on an AI crewed or even an empty vehicle, it will only affect a vehicle controlled by a human pilot. |
    | **Syntax**: | *unit* action ["autoHover", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is any vehicle that is capable of hovering. |
    | **Example**: | chopperOne <action> ["autoHover", chopperOne] |

## CancelAction

:   |  |  |
    | --- | --- |
    | **Description**: | Cancels an action in progress. The target unit will complete it is current animation, although the action itself will not be performed. |
    | **Syntax**: | *unit* action ["cancelAction", *targetUnit*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetUnit* is any unit that is in the process of performing an action. |
    | **Example**: | soldierOne <action> ["CancelAction", soldierOne] |

## CancelLand

:   |  |  |
    | --- | --- |
    | **Description**: | Cancels autopilot landing for an aircraft, including AI controlled aircraft. |
    | **Syntax**: | *unit* action ["cancelLand", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is any vehicle that is currently performing an autopilot landing. |
    | **Example**: | planeOne <action> ["cancelLand", planeOne] |

## CancelTakeFlag

:   |  |  |
    | --- | --- |
    | **Description**: | Cancels taking of a flag. The unit will complete the taking/action animation, but the flag will remain attached to it is current object. This action needs to be executed while the flag is being taken (which happens after the unit completes the taking/action animation) to prevent a unit taking the flag. For example, if a person is taking a flag from a flagpole, then the cancelTakeFlag action should be executed while the flag is descending the flagpole. |
    | **Syntax**: | *unit* action ["cancelTakeFlag", *targetFlag*] |
    |  | Where *unit* is any unit that is currently taking a flag (no action animation is performed) and *targetFlag'* is a flag object. |
    | **Example**: | westSoldierOne <action> ["cancelTakeFlag", eastFlag] |

## Deactivate

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a unit to deactivate and take a active satchel charge placed by any unit. This action can be performed upon a satchel object from any distance. |
    | **Syntax**: | *unit* action ["deactivate", *targetUnit*, *targetObject*] |
    |  | Where *unit* is any unit (they will perform the action animation as if deactivating a satchel charge). *targetUnit* will have the deactivated satchel charge added to it is inventory. *targetObject* is the armed satchel object to be deactivated (class "pipeBomb" or "timeBomb"). |
    | **Examples**: | soldierOne <action> ["deactivate", soldierOne, mySatchelCharge] |
    |  | soldierOne <action> ["deactivate", soldierOne, <nearestObject> [soldierOne, "pipeBomb"]] |

## DeactivateMine

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a unit to deactivate any armed landmine that is within about two meters of a unit. Neither unit requires the ability to disable landmines. |
    | **Syntax**: | *unit* action ["deactivateMine", *targetUnit*] |
    |  | Where *unit* is any unit, who will perform the action animation. The closest landmine to *targetUnit* will be deactivated. |
    | **Example**: | soldierOne <action> ["deactivateMine", soldierOne] |

## Diary

:   |  |  |
    | --- | --- |
    | **Description**: | Use and effects unknown. |
    | **Syntax**: | *unit* action ["diary", *<target>*] |
    |  |  |
    | **Example**: |  |

## DropMagazine

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to drop a magazine either into another unit (both persons and vehicles), or onto the ground (creating a new WeaponHolder object). Magazines can be dropped into other units at any distance. |
    | **Syntax**: | *unit* action ["dropMagazine", *targetUnit*, *"magazineName"*] |
    |  | Where *unit* is the person to drop a magazine (the action animation will be performed), *targetUnit* is either another unit into which the magazine will be dropped, or the same unit that is dropping the magazine. *"magazineName"* is the classname (string) of the magazine to be dropped (see the [ArmA weapons list](ArmA__Weapons "ArmA: Weapons") for magazine classnames). |
    | **Examples**: | soldierOne <action> ["dropMagazine", soldierOne, "30Rnd_545x39_AK"] soldierOne <action> ["dropMagazine", ammoCrateOne, "30Rnd_545x39_AK"] |

## DropWeapon

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to drop a weapon and all associated magazines either into another unit (including persons and vehicles), or onto the ground (creating a new WeaponHolder object). Weapons can be dropped into other units at any distance. |
    | **Syntax**: | *unit* action ["dropWeapon", *targetUnit*, *"weaponName"*] |
    |  | Where *unit* is the person to drop a weapon (the action animation will be performed), *targetUnit* is either another unit into which the weapon will be dropped, or the same unit that is dropping the weapon to place it onto the ground. *"weaponName"* is the classname (string) of the weapon to be dropped (see the [ArmA weapons list](ArmA__Weapons "ArmA: Weapons") for classnames). |
    | **Examples**: | soldierOne <action> ["dropWeapon", soldierOne, "AK74GL"] soldierOne <action> ["dropWeapon", ammoCrateOne, "RPG7V"] |

## Eject

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to eject out of the vehicle they are currently inside. If the unit was the driver of the vehicle, the vehicle will retain it is steering control input and it is engine will remain on. This action has a global effect when used on a local unit in multiplayer. If the vehicle parameter used is an moving aircraft, the ejecting person will use a parachute (and likewise if it is not an moving aircraft, no parachute will be used). |
    | **Syntax**: | *unit* action ["eject", *vehicle*] |
    |  | Where *unit* is the person to eject from their current vehicle, and *vehicle* is any vehicle (generally the vehicle *unit* is within). |
    | **Example**: | soldierOne <action> ["eject", <vehicle> soldierOne] |

## EngineOn

:   |  |  |
    | --- | --- |
    | **Description**: | Turns a vehicle's engine on. This command will not override an AI driver's desires. |
    | **Syntax**: | *unit* action ["engineOn", *targetVehicle*] |
    |  | Where *unit* is any unit, and *targetVehicle* is the vehicle to start it is engine. |
    | **Example**: | soldierOne <action> ["engineOn", <vehicle> soldierOne] |

## EngineOff

:   |  |  |
    | --- | --- |
    | **Description**: | Turns a vehicle's engine off. This command will not override an AI driver's desires. |
    | **Syntax**: | *unit* action ["engineOff", *targetVehicle*] |
    |  | Where *unit* is any unit, and *targetVehicle* is the vehicle to have it is engine turned off. |
    | **Example**: | soldierOne <action> ["engineOff", <vehicle> soldierOne] |

## FireInFlame

:   |  |  |
    | --- | --- |
    | **Description**: | Ignites a fireplace object (from any distance). |
    | **Syntax**: | *unit* action ["fireInFlame", *targetObject*] |
    |  | Where *unit* is any unit(the action animation will be performed), and *targetObject* is the fireplace to be ignited. |
    | **Example**: | soldierOne <action> ["fireInFlame", firePlaceOne] |

## FirePutDown

:   |  |  |
    | --- | --- |
    | **Description**: | Extinguishes a fireplace object (from any distance). |
    | **Syntax**: | *unit* action ["firePutDown", *targetObject*] |
    |  | Where *unit* is any unit (the action animation will be performed), and *targetObject* is the fireplace to be extinguished. |
    | **Example**: | soldierOne <action> ["firePutDown", firePlaceOne] |

## FlapsUp

:   |  |  |
    | --- | --- |
    | **Description**: | Adjusts an aircraft's flaps upwards one notch. AI pilot's will instantly adjust their flaps to whatever setting they feel is suitable. |
    | **Syntax**: | *unit* action ["flapsUp", *targetVehicle*] |
    |  | Where *unit* is any unit (the action animation will not be performed), and *targetVehicle* is the aircraft to have it is flaps adjusted. |
    | **Example**: | harrierOne <action> ["flapsUp", harrierOne] |

## FlapsDown

:   |  |  |
    | --- | --- |
    | **Description**: | Adjusts an aircraft's flaps down one notch. AI pilot's will instantly adjust their flaps to whatever setting they feel is suitable. |
    | **Syntax**: | *unit* action ["flapsDown", *targetVehicle*] |
    |  | Where *unit* is any unit (the action animation will not be performed), and *targetVehicle* is the aircraft to have it is flaps adjusted. |
    | **Example**: | harrierOne <action> ["flapsDown", harrierOne] |

## Gear

:   |  |  |
    | --- | --- |
    | **Description**: | UnitName opens the gear of <target unit> (but only if he is within normal range) and plays the "pick up" animation, allowing transfer of gear between the two units. This works even if <target unit> does not normally have a gear action (for instance between two soldiers). Using "" or ObjNull for <target unit> will drop the gear on the ground, but it will take a little while before the game recognizes the weapon holder. |
    | **Syntax**: | *unit* action ["gear", targetUnit] |
    | **Example**: | SoldierOne <action> ["Gear", SoldierTwo] |

## GetInCargo

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly moves a person to the appropriate boarding position of a vehicle, then they attempt to board the vehicle as cargo, in a specific cargo position if given as an optional parameter, otherwise in the first available cargo position. If the specific position is already occupied, the person will board in the first available cargo position. If the all cargo positions are already occupied by living persons, or no cargo position exists, the boarding will fail. |
    | **Syntax**: | *unit* action ["getInCargo", *targetVehicle*] |
    |  | *unit* action ["getInCargo", *targetVehicle*, *positionNumber*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded. *positionNumber is a specific cargo position index number.* |
    | **Examples**: | soldierOne <action> ["getInCargo", truckOne] soldierOne <action> ["getInCargo", truckOne, 0] |

## GetInCommander

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly moves a person (who is not already in a vehicle) to the appropriate boarding position of a vehicle, they then attempt to board the vehicle as the commander. The boarding will fail if the position is already occupied or does not exist. |
    | **Syntax**: | *unit* action ["getInCommmander", *targetVehicle*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded. |
    | **Example**: | soldierOne <action> ["getInCommmander", tankOne] |

## GetInDriver

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly moves an person (who is not already in a vehicle) to the appropriate boarding position of a vehicle, then they attempt to board the vehicle as the driver/pilot. The boarding will fail if the position is already occupied or does not exist. |
    | **Syntax**: | *unit* action ["getInDriver", *targetVehicle*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded. |
    | **Example**: | soldierOne <action> ["getInDriver", carOne] |

## GetInGunner

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly moves a person (who is not already in a vehicle) to the appropriate boarding position of a vehicle, then they attempt to board the vehicle as the primary gunner. If the gunner position is already occupied by another living person or it does not exist, the boarding will fail. Also see [getInTurret](#GetInTurret). |
    | **Syntax**: | *unit* action ["getInGunner", *targetVehicle*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded. |
    | **Example**: | soldierOne <action> ["getInGunner", mySpotlight] |

## GetInPilot

:   |  |  |
    | --- | --- |
    | **Description**: | This action is identical to [getInDriver](#GetInDriver). It instantly moves an person (who is not already in a vehicle) to the appropriate boarding position of a vehicle, then they attempt to board the vehicle as the driver/pilot. The boarding will fail if the position is already occupied or does not exist. |
    | **Syntax**: | *unit* action ["getInPilot", *targetVehicle*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded. |
    | **Example**: | pilotOne <action> ["getInPilot", chopperOne] |

## GetInTurret

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly moves a person (who is not already in a vehicle) to the appropriate boarding position of a vehicle, then they attempt to board the vehicle as the specified turret user. If the turret position is already occupied by another living person the boarding will fail. If the turret position does not exist, ArmA may crash. See also [getInGunner](#GetInGunner). |
    | **Syntax**: | *unit* action ["getInTurret", *targetVehicle*, *turretArray*] |
    |  | Where *unit* is the person to board, and *targetVehicle* is the vehicle to be boarded, and *turretArray* is an array defining the turret. For example, *[1]* would be a vehicle's second turret, and *[0, 2, 1]* is the second turret of the third turret of the first turret. A vehicle's turret order is defined in it is class CfgVehicles of the Config. |
    | **Examples**: | gunnerTwo <action> ["getInTurret", myUH60MG, [1]] tankCommanderOne <action> ["getInTurret", myT72, [0,1]] |

## GetOut

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to disembark from a vehicle, without a parachute in the case of aircraft. See also [eject](#Eject). |
    | **Syntax**: | *unit* action ["getOut", *targetVehicle*] |
    |  | Where *unit* is the person to disembark, and *targetVehicle* is the vehicle to disembark from. |
    | **Example**: | soldierOne <action> ["getOut", carOne] |

## HandGunOn

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to ready their hand gun (if equiped). This action may not work if the unit does not have a primary rifle. |
    | **Syntax**: | *unit* action ["handGunOn", *targetUnit*] |
    |  | Where *unit* is any unit (who will not play the action animation), and *targetUnit* is the unit who will ready their pistol. |
    | **Example**: | soldierOne <action> ["handGunOn", soldierOne] |

## HandGunOff

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to return a readied pistol to it is holster, then switch to the primary rifle. This action may not work if the unit does not have a primary rifle. |
    | **Syntax**: | *unit* action ["handGunOff", *targetUnit*] |
    |  | Where *unit* is any unit (who will not play the action animation), and *targetUnit* is the person to holster it is pistol. |
    | **Example**: | soldierOne <action> ["handGunOff", soldierOne] |

## Heal

:   |  |  |
    | --- | --- |
    | **Description**: | Instantly teleports a person unit to the target medic. The target medic then heals the unit. If the target unit is not a medic, the animations will still be played, but no healing occurs. If the medic is within a vehicle, no teleporting will occur and the wounded unit will only be healed if they are already within healing range (a few meters). |
    | **Syntax**: | *unit* action ["heal", *targetUnit*] |
    |  | Where *unit* is a wounded person, and *targetUnit* is the medic to do the healing. |
    | **Example**: | soldierOne <action> ["heal", medicOne] |

## HideBody

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to bend down and hide (bury) a body in the ground. The body is automatically deleted within a few seconds. The person performing the action does not require the ability to hide bodies, and may be any distance from the body. |
    | **Syntax**: | *unit* action ["hideBody", *targetUnit*] |
    |  | Where *unit* is a person, and *targetUnit* is a dead person. |
    | **Example**: | soldierOne <action> ["hideBody", soldierTwo] |

## InGameMenu

:   |  |  |
    | --- | --- |
    | **Description**: | Use and effects unknown. |
    | **Syntax**: | *unit* action ["inGameMenu", *<target>*] |
    |  |  |
    | **Example**: |  |

## LadderDown

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to play an animation as if mounting the top of a ladder, then instantly teleport onto the specified ladder in the specified position. If the person is controlled by AI, they will automatically climb up or down the ladder. If the 2 parameter syntax is used, the person will become stuck in the ladder mounting animation state until the [ladderOff](#ladderOff) action is executed upon them. It may also crash ArmA (pre 1.09). |
    | **Syntax**: | *unit* action ["ladderDown", *targetObject*] |
    |  | *unit* action ["ladderDown", *targetObject*, *ladderNumber*, *positionNumber*] |
    |  | Where *unit* is any person unit, *targetObject* is an object with a ladder, *ladderNumber* is a number defining the desired ladder, and *positionNumber* is a number defining the desired position. |
    | **Example**: | soldierOne <action> ["ladderDown", (<position> soldierOne <nearestObject> 452221), 0, 1] |

## LadderUp

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to play an animation as if mounting the bottom of a ladder, then instantly teleport onto the specified ladder in the specified position. If the person is controlled by AI, they will automatically climb up or down the ladder. If the 2 parameter syntax is used, the person will become stuck in the ladder mounting animation state until the [ladderOff](#ladderOff) action is executed upon them. It may also crash ArmA (pre 1.09). |
    | **Syntax**: | *unit* action ["ladderUp", *targetObject*] |
    |  | *unit* action ["ladderUp", *targetObject*, *ladderNumber*, *positionNumber*] |
    |  | Where *unit* is any person unit, *targetObject* is an object with a ladder, *ladderNumber* is a number defining the desired ladder, and *positionNumber* is a number defining the desired position. |
    | **Example**: | soldierOne <action> ["ladderUp", (<position> soldierOne <nearestObject> 452221), 0, 0] |

## LadderOff

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to dismount from any ladder of the specified object they may be happen to be on. The alternative 3 parameter syntax expects a number, the use of which is not known. |
    | **Syntax**: | *unit* action ["ladderOff", *targetObject*] |
    |  | *unit* action ["ladderDown", *targetObject*, *unknownNumber*] |
    |  | Where *unit* is any person unit, *targetObject* is the object with a ladder that the person is currently upon, *unknownNumber* is a number. |
    | **Example**: | soldierOne <action> ["ladderOff", (<position> soldierOne <nearestObject> 452221)] |

## LadderOnDown

:   |  |
    | --- |
    | **Description**: This action appears to be identical to [LadderDown](#LadderDown). |

## LadderOnUp

:   |  |
    | --- |
    | **Description**: This action appears to be identical to [LadderUp](#LadderUp). |

## Land

:   |  |  |
    | --- | --- |
    | **Description**: | Turns on autopilot landing for an aircraft, including AI controlled aircraft. The aircraft will land at the closest airfield. |
    | **Syntax**: | *unit* action ["Land", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is a vehicle that can perform an autopilot landing. |
    | **Example**: | planeOne <action> ["Land", planeOne] |

## LandGear

:   |  |  |
    | --- | --- |
    | **Description**: | Lowers the landing gear of an aircraft. Only works on player controlled aircraft. |
    | **Syntax**: | *unit* action ["LandGear", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is a vehicle that can perform an autopilot landing. |
    | **Example**: | planeOne <action> ["LandGear", planeOne] |

## LandGearUp

:   |  |  |
    | --- | --- |
    | **Description**: | Raises the landing gear of an aircraft. Only works on player controlled aircraft. |
    | **Syntax**: | *unit* action ["LandGearUp", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is a vehicle that can perform an autopilot landing. |
    | **Example**: | planeOne <action> ["LandGearUp", planeOne] |

## LightOff

:   |  |  |
    | --- | --- |
    | **Description**: | Turns off the headlights of an empty vehicle. If the vehicle is AI-controlled (either as the lone driver, or as the commander/gunner) then the light status depends on the AI's [behaviour](behaviour "behaviour") mode ("combat" or "stealth" = lights off, any other mode = lights on). |
    | **Syntax**: | *unit* action ["lightOff", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is a vehicle with lights. |
    | **Example**: | <player> <action> ["lightOff", <vehicle> <player>] |

## LightOn

:   |  |  |
    | --- | --- |
    | **Description**: | Turns on the headlights of an empty vehicle. If vehicle is AI-controlled, see notes under the [LightOff](ArmA__Actions#LightOff "ArmA: Actions") action. |
    | **Syntax**: | *unit* action ["lightOn", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is a vehicle with lights. |
    | **Example**: | <player> <action> ["lightOn", spotLight] |

## LoadMagazine

:   |  |  |
    | --- | --- |
    | **Description**: | Use and effects unknown. |
    | **Syntax**: | Unknown, something like - *unit* action ["loadMagazine", <target>, <magazine creator>, <number>, <number> ,<weapon name>, <muzzle name>] |
    |  | Expects a 7 element array. ArmA crashes when given incompatible syntax or data with this action, making it hard to test. |
    | **Example**: | <player> <action> ["loadmagazine",<player>, <player>, 0, 1 ,"vbs2_us_m16a2_iron_gla", "vbs2_us_m16a2_iron_gla"] |

## ManualFire

:   |  |  |
    | --- | --- |
    | **Description**: | Enables manual fire mode for a player unit that is driver or commander of a vehicle. This action toggled manual fire mode in old versions of ArmA. |
    | **Syntax**: | *unit* action ["manualFire", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is the vehicle in which manual fire mode is to be enabled. |
    | **Example**: | <player> <action> ["ManualFire", <vehicle> <player>] |

## ManualFireCancel

:   |  |  |
    | --- | --- |
    | **Description**: | Disables manual fire mode for a player unit that is driver or commander of a vehicle. |
    | **Syntax**: | *unit* action ["manualFireCancel", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is the vehicle in which manual fire mode is to be disabled. |
    | **Example**: | <player> <action> ["manualFireCancel", <vehicle> <player>] |

## MarkEntity

:   |  |  |
    | --- | --- |
    | **Description**: | Use and effects unknown. |
    | **Syntax**: | *unit* action ["markEntity", <target>] |
    |  |  |
    | **Example**: |  |

## MoveToCargo

:   |  |  |
    | --- | --- |
    | **Description**: | Move a unit to the chosen cargo position within a vehicle. If another unit is already in that position, the units will swap positions. (possibly alternate syntax to place unit in first empty cargo position?) |
    | **Syntax**: | *unit* action ["moveToCargo", *targetVehicle*, *cargoPosition*] |
    |  | Where *unit* is a unit within *targetVehicle*, and *cargoPosition* is the number of the desired cargo position (0 being the first). |
    | **Example**: | <player> <action> ["moveToCargo", <vehicle> <player>, 2] |

## MoveToCommander

:   |  |  |
    | --- | --- |
    | **Description**: | Move a unit to the commander's position within a vehicle. If another unit is already in that position, the units will swap positions. |
    | **Syntax**: | *unit* action ["moveToCommander", *targetVehicle*] |
    |  | Where *unit* is a unit within *targetVehicle*. |
    | **Example**: | <player> <action> ["moveToCommander", <vehicle> <player>] |

## MoveToDriver

:   |  |  |
    | --- | --- |
    | **Description**: | Move a unit to the driver's position within a vehicle. If another unit is already in that position, the units will generally swap positions, although in some scenarios this action may not work (although having the existing driver move always works). |
    | **Syntax**: | *unit* action ["moveToDriver", *targetVehicle*] |
    |  | Where *unit* is a unit within *targetVehicle*. |
    | **Example**: | <player> <action> ["moveToDriver", <vehicle> <player>] |

## MoveToGunner

:   |  |  |
    | --- | --- |
    | **Description**: | Move a unit to the primary gunner's position within a vehicle. If another unit is already in that position, the units will swap positions. See also [moveToTurret](#MoveToTurret). |
    | **Syntax**: | *unit* action ["moveToGunner", *targetVehicle*] |
    |  | Where *unit* is a unit within *targetVehicle*. |
    | **Example**: | <player> <action> ["moveToGunner", <vehicle> <player>] |

## MoveToPilot

:   |  |
    | --- |
    | **Description**: Identical to [moveToDriver](#MoveToDriver). |

## MoveToTurret

:   |  |  |
    | --- | --- |
    | **Description**: | Move a unit to the chosen turret position within a vehicle. If another unit is already in that position, the units will swap positions. |
    | **Syntax**: | *unit* action ["moveToTurret", *targetVehicle*, *turretArray*] |
    |  | Where *unit* is a unit within *targetVehicle*, and *turret Array* is an array referring to the desired turret (for example, [0,1,2] refers to the third turret of the second turret of the first turret of the vehicle). |
    | **Examples**: | <player> <action> ["moveToTurret", <vehicle> <player>, [0]] <player> <action> ["moveToTurret", <vehicle> <player>, [0,1]] |

## None

:   |  |  |
    | --- | --- |
    | **Description**: | Use and effects unknown. |
    | **Syntax**: | *unit* action ["none", *<target>*] |
    |  |  |
    | **Example**: |  |

## NVGoggles

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a unit to put on it is night vision goggles. AI controlled units will automatically put on and take off goggles depending on daylight. |
    | **Syntax**: | *unit* action ["nvGoggles", *<anything>*] |
    |  | Where *unit* is the unit to put on NVGoggles, and *<anything>* can be anything (it seems to not be used at all, but the action parameter array must contain at least two elements). |
    | **Example**: | <player> <action> ["nvGoggles", <player>] |

## NVGogglesOff

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a unit to take off it is night vision goggles. AI controlled units will automatically put on and take off goggles depending on daylight. |
    | **Syntax**: | *unit* action ["nvGogglesOff", *<anything>*] |
    |  | Where *unit* is the unit to put on goggles, and *<anything>* can be anything (it seems not to be used at all, but the action parameter array must contain at least two elements). |
    | **Example**: | <player> <action> ["nvGogglesOff", <player>] |

## Rearm

:   |  |  |
    | --- | --- |
    | **Description**: | Causes an occupied vehicle or person to rearm from any object with some ammoCargo (generally an ammo truck) in the case of vehicles, or some magazines in it is cargo in the case of a rearming person. The rearming vehicle/person can be any distance from the rearming object. Rearming vehicles takes some time and will be interrupted if the vehicle starts to move. A rearming person will bend down as if picking up something. |
    | **Syntax**: | *unit* action ["rearm", *reamingObject*] |
    |  | Where *unit* is the occupied vehicle or person to be rearmed, and *rearmingObject* is the object from which to rearm. |
    | **Examples**: | tankOne <action> ["rearm", ammoTruckOne] soldierOne <action> ["rearm", ammoTruckOne] |

## Refuel

:   |  |  |
    | --- | --- |
    | **Description**: | Causes an occupied vehicle to refuel from any object with some fuelCargo (generally an refueling truck). The refueling object can be any distance from the vehicle. Refueling takes some time and will be interrupted if the vehicle starts to move. |
    | **Syntax**: | *vehicle* action ["refuel", *refuelingObject*] |
    |  | Where *vehicle* is the occupied vehicle to be refueled, and *refuelingObject* is the object from which to refuel. |
    | **Example**: | tankOne <action> ["refuel", refuelTruckOne] |

## Repair

:   |  |  |
    | --- | --- |
    | **Description**: | Causes an occupied vehicle to repair from any object with some repairCargo (generally an repair truck). The repair object can be any distance from the vehicle. Repairing takes some time and will be interrupted if the vehicle starts to move. |
    | **Syntax**: | *vehicle* action ["repair", *repairingObject*] |
    |  | Where *vehicle* is the occupied vehicle to be repaired, and *repairingObject* is the object from which to repair. |
    | **Example**: | tankOne <action> ["refuel", repairTruckOne] |

## ReturnFlag

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to return a flag from a nearby dead person back to it is flagpole. As of ArmA v1.12 this action is bugged and can not be used upon flags attached to destroyed vehicles. |
    | **Syntax**: | *unit* action ["returnFlag", *targetObject*] |
    |  | Where *unit* is any person, and *targetObject* is the dead person with a flag to be returned. |
    | **Example**: | soldierOne <action> ["returnFlag", westFlag] |

## RepairVehicle

**OA only. Required version 1.54.**

:   |  |  |
    | --- | --- |
    | **Description**: | Causes an Engineer unit to repair an object using their Engineer Repair ability (from v1.54). The Engineer can be any distance from the vehicle. Repairing takes some time. If *unit* is not the Engineer class no repairs are made but the animation will still play. |
    | **Syntax**: | *unit* action ["repairVehicle", *vehicle*] |
    |  | Where *unit* is an Engineer unit, and *vehicle* is the object to repair. |
    | **Example**: | engineerOne <action> ["repairVehicle", truckOne] |

## Salute

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to salute. AI controlled units will only make a momentary salute, unless the AI is in safe or careless behaviour mode. |
    | **Syntax**: | *unit* action ["salute", *targetUnit*] |
    |  | Where *unit* is any unit (no animation is performed), and *targetUnit* is the person to make the salute. |
    | **Example**: | soldierOne <action> ["salute", soldierOne] |

## ScudCancel

:   |  |  |
    | --- | --- |
    | **Description**: | There is no Scud Launcher in ArmA, however this action (probably) remains in the engine from the days of Operation Flashpoint. |
    | **Syntax**: | *unit* action ["scudCancel", *targetVehicle*] |
    |  | Syntax unknown. |
    | **Example**: |  |

## ScudLaunch

:   |  |  |
    | --- | --- |
    | **Description**: | There is no Scud Launcher in ArmA, however this action (probably) remains in the engine from the days of Operation Flashpoint. |
    | **Syntax**: | *unit* action ["scudLaunch", *targetVehicle*] |
    |  | Syntax unknown. |
    | **Example**: |  |

## ScudStart

:   |  |  |
    | --- | --- |
    | **Description**: | There is no Scud Launcher in ArmA, however this action (probably) remains in the engine from the days of Operation Flashpoint. |
    | **Syntax**: | *unit* action ["scudStart", *targetVehicle*] |
    |  | Syntax unknown. |
    | **Example**: |  |

## SetTimer

**unitOne action ["SetTimer", unitTwo, <bombName>]**

Soldier 'unitOne' plays the action animation. UnitTwo activates and adds thirty seconds to the timer for a satchel charge. Neither unit needs to be near the satchel.
Charge has to be places first using *unitname Fire ["pipebombmuzzle", "pipebombmuzzle", "pipebomb"]* command.

## SitDown

:   |  |  |
    | --- | --- |
    | **Description**: | Causes a person to sit down on the ground (or get up, if already sitting). AI controlled units will only stay seated if they are in safe or careless behaviour mode. |
    | **Syntax**: | *unit* action ["sitDown", *targetUnit*] |
    |  | Where *unit* is any unit (no animation is performed), and *targetUnit* is the person who is to sit down. |
    | **Example**: | soldierOne <action> ["sitDown", soldierOne] |

## StrokeFist

:   |  |  |
    | --- | --- |
    | **Description**: | Does nothing. There is no punch animation in ArmA, however this action (presumably) remains in the engine from the days of Operation Flashpoint. |
    | **Syntax**: | *unit* action ["strokeFist", *targetVehicle*] |
    |  | Syntax unknown. |
    | **Example**: |  |

## StrokeGun

:   |  |  |
    | --- | --- |
    | **Description**: | Does nothing (other than making a person twitch a little). There is no suitable animation for this action in ArmA, however this action (presumably) remains in the engine from the days of Operation Flashpoint. |
    | **Syntax**: | *unit* action ["strokeGun", *targetVehicle*] |
    |  | Syntax unknown. |
    | **Example**: |  |

## Surrender

:   |  |  |
    | --- | --- |
    | **Description**: | Makes unit to put weapon on shoulder and put hands behind the head temporarily. For the lasting effect all weapons from the unit should be removed first. |
    | **Syntax**: | *unit* action ["Surrender", *targetUnit*] |
    |  | Where *unit* is any unit, and *targetUnit* is the unit to surrender. |
    | **Example**: | soldierOne <action> ["Surrender", soldierTwo] |

## SwitchMagazine

**<unit> action ["SwitchMagazine", <target vehicle>, <target unit>, <mode index>]**

Target unit switches to the given firing mode index. This allows selection of any firing mode for any weapon carried by a soldier, or mounted on a weapon. First are the firing modes for the primary weapon (index 0 upwards), then secondary weapon, then optics, then pistol, then thrown and placed weapons. Changing to NVGoggles just plays an animation, not actually setting NV mode. Unfortunately, the list of firing modes seems to only be created when a soldier is initiated; modes are removed from the list when a weapon is dropped and not re-added when a weapon is picked up. Thus, only use this during the initiation phase of the soldier. On vehicles, where the weapons are not likely to be changed, this action might be useful after the vehicle has been initiated.

If the mode index is higher than available indices, it assumes index 0.

If you just want to change the muzzle used, rather than the firing mode, the standard command [selectWeapon](selectWeapon "selectWeapon") is generally more useful.

Example:

gameLogic <action> ["SwitchMagazine", unit1, unit1, 3];
gameLogic <action> ["SwitchMagazine", m1a1, <gunner> m1a1, 1];

## SwitchWeapon

**unitOne action ["SwitchWeapon", <target unit>, <target unit>, <muzzle index>]**

UnitOne plays the action animation. Target unit switches to the given muzzle/mode index. Target unit can also be a vehicle. The weapons array is a list of all weapon modes specific to each weapon, muzzle and firing mode combination.

Example:

unit2 <action> ["SwitchWeapon",unit1,unit1,7]
<player> <action> ["SwitchWeapon", <vehicle> <player>, <vehicle> <player>, 3]

## TakeFlag

**unitname action ["TakeFlag", flag1]**

Soldier 'unitname' takes control of 'flag1'. He must be close to the flagpole and it must belong to an enemy side.

Example:

SoldierOne <action> ["TakeFlag", FlagOne]

## TakeMagazine / TakeWeapon

**unitname action ["TakeMagazine", (vehiclename or unitname), "MAGAZINENAME"]**  
**unitname action ["TakeWeapon", (vehiclename or unitname), "WEAPONNAME"]**

Soldier 'unitname' takes one magazine/weapon of specified type ([see list](offline_stub "Category:Weapons")) from the ground (Weaponholder) or from named vehicle (ammo box, car, etc.).  
Transfer happens immediately and via teleportation. Unit1 plays pickup animation at its current position, no matter where 'weapon or magazine' is.

Example:

SoldierOne <action> ["TakeMagazine", SoldierTwo, "RPGLauncher"]

## TakeMine

**unitName action ["TakeMine", <target unit>]**

UnitName will perform the action animation. The closest mine that is within two meters of the target unit will be placed into the target unit's inventory.

Example:

unit1 <action> ["takeMine",unit2]

## Talk

**["Talk", <target>]**

## TeamSwitch

**<current unit> action ["TeamSwitch ", <unit>]**

Opens the normal team-switch dialog. <current unit> will be greyed out in the list and thus unselectable. The effect of the second array element is unknown, but it must be a unit.
Works in single-player game only (in MP games, will just momentarily show the mouse cursor without the team-switch window being shown).

Example:

<player> <action> ["TeamSwitch", <player>]

## TouchOff

**unitOne action ["TouchOff", unitTwo]**

Soldier 'unitOne' plays the action animation. UnitTwo's satchels are "touched off". UnitTwo must be within range (300m) of his satchels to touch them off.

Example:

unitname <action> ["TouchOff", unitname]

## TurnIn / TurnOut

**unitName action ["TurnIn", vehicleName]**  
**unitName action ["TurnOut", vehicleName]**

Crew of 'vehiclename' turns in/out (gets in and out of hatches). UnitName must be a player in effective commander of vehicleName. AI will automatically turn in/out based on their current behaviour mode.

Examples:

TankOne <action> ["TurnIn", TankOne]
<player> <action> ["TurnOut", <vehicle> <player>]

## UseMagazine

**["UseMagazine", <target>, <magazine creator>, <number>, <number>]**

This makes the target bend down, like he's using an ammo crate. I don't notice anything else happening. I don't know what the number values at the end do.

Example:

<player> <action>["UseMagazine", <player>, <player>, 0, 0]

## User

**unitName ["User", <target unit>, <action index>]**

Soldier 'unitName' does nothing. Executes the custom action with the given index of the the target unit. Indexes are based upon the order in which the actions are added to the unit. See [addAction](addAction "addAction").

Example:

gameLogic <action> ["User", <player>, 3]

## UserType

**["UserType", <target>, <action index>]**

As of ArmA version 1.08, using this action type will cause ArmA to crash to desktop.

## UseWeapon

**unitOne ["UseWeapon", <target vehicle>, <target unit>, <weapon index>]**

Soldier 'unitOne' will play the action animation. Target unit will fire the specified unit's position in the target vehicle's (can be the unit itself) weapon mode index. The indexes seem to be based upon the order in which weapons are added to the unit/vehicle, with each weapon's muzzle's fire mode having an unique index. Weapons can be fired in this way from a not-readied position (eg, firing a rifle on a soldiers back). Pistols will fire from the current weapon's proxy. It can also be used to sound the horn on AI controlled vehicles.

Examples:

gameLogic <action> ["useWeapon",unit1,unit1,16]
gameLogic <action> ["useWeapon",<vehicle> unit1,unit1,0]
gameLogic <action> ["useWeapon",myTank,<gunner> myTank,1]
gameLogic <action> ["useWeapon",myTank,<commander> myTank,0]

## WeaponInHand / WeaponOnBack

**unitName action ["WeaponInHand",<target unit>]**  
**unitName action ["WeaponOnBack",<target unit>]**

Soldier 'unitName' does nothing, 'target unit' moves his weapon from/to the safety position (gun held across chest pointing at the ground).
Change is persistent with player, but AI units will change back to suit their current [behaviour mode](setBehaviour "setBehaviour"). AI generally keep their rifles safe unless moving or targeting.  
(*VBS2 calls this action "PutWeaponOnBack"*)

Example:

SoldierOne <action> ["WeaponOnBack", SoldierTwo]

# Unsorted actions found in UI.pbo/config.bin

## LoadOtherMagazine

## LoadEmptyMagazine

## PutWeapon

is synonym for DropWeapon (same syntax)?

## PutMagazine

is synonym for DropMagazine (same syntax)?

## StartTimer

is synonym for SetTimer (same syntax) ?

## HideWeapon

unit action ["hideWeapon",<object>,<object>,<Number>]

## MarkWeapon

## HandGunOffStand

## HandGunOnStand

## TakeDropMagazine/TakeDropWeapon

## AddBag

OA only.

## ArtilleryComputer

OA only. Required version 1.54.

:   |  |  |
    | --- | --- |
    | **Description**: | Opens up Artillery Computer display just like the one in action menu for a mortar. Unit has to be in gunner position or display will immediately close. |
    | **Syntax**: | *unit* action ["ArtilleryComputer", *artillery*] |
    |  | Where *unit* is any unit, and *artillery* is the artillery weapon |
    | **Example**: | soldierOne <action> ["ArtilleryComputer", mortarOne] |

## Assemble

Arma 2: Operation Arrowhead only.

Example:

_unit <action> ["Assemble", (<nearestObject> [_unit, "Tripod_Bag"])];

## AutoHoverCancel

:   |  |  |
    | --- | --- |
    | **Description**: | Toggles auto-hovering off. Note that while the auto-hover status can be toggled on an AI crewed or even an empty vehicle, it will only affect a vehicle controlled by a human pilot. |
    | **Syntax**: | *unit* action ["autoHover", *targetVehicle*] |
    |  | Where *unit* is any unit (no action animation is performed) and *targetVehicle* is any vehicle that is capable of hovering. |
    | **Example**: | chopperOne <action> ["autoHover", chopperOne] |

## Disassemble

OA only.

:   |  |  |
    | --- | --- |
    | **Description**: | Takes assembled weapon to parts (carry bags). Assembled weapon object reference may need to be kept for assembly. |
    | **Syntax**: | *unit* action ["Disassemble", *weapon*] |
    |  | Where *unit* is any unit and *weapon* is assembled weapon |
    | **Example**: | soldierOne <action> ["Disassemble", mortarOne] |

## DropBag

Works the same as dropWeapon and dropMagazine, but with backpacks. Syntax:

unit1 action ["dropbag", unit2, (typeOf unitBackPack unit1)];

unit1 will perform the 'gear' action, and unit1's backpack will be moved to unit2, IF unit2 has free backpack space. Will actually transfer backpack + content (if applicable). Units do not need to be close for this to work. Note: if unit2 already has a backpack, unit1's backpack will drop to the ground at unit2's feet, and be unavailable (for picking up/using).

OA only.

## FirstAid

## GetOver

## GunLightOff

OA only.

## GunLightOn

OA only.

## HealSoldier

## IRLaserOff

OA only.

## IRLaserOn

OA only.

## OpenBag

OA only.

## PutBag

OA only.

_unit action ["putbag", _unit];

_unit will bend down and place his backpack on the ground.

## TakeBag

OA only.

## Tell

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Actions&oldid=329490>"

[Category](offline_stub "Special:Categories"):

* [Actions](offline_stub "Category:Actions")