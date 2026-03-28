From Bohemia Interactive Community

(Redirected from [Arma 3 Countermeasures](index "Arma 3 Countermeasures"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

Countermeasures, detection of locking, tracking and missiles in flight.

## Mechanics

ⓘ

Ground vehicles with Incoming Missile Detection ability use the same SENS display as air vehicles to display threats. See the **[Custom Panels](Arma_3__Custom_Info "Arma 3: Custom Info")** page for details.

|  |  |  |
| --- | --- | --- |
| [Different types of targets on the radar](offline_stub "Different types of targets on the radar") | Player's vehicle is being locked by an enemy | ammo [weaponLockSystem](A3_Targeting_config_reference#weaponLockSystem "A3 Targeting config reference") *matches*  vehicle [lockDetectionSystem](A3_Targeting_config_reference#lockDetectionSystem "A3 Targeting config reference") |
| [Different types of targets on the radar](offline_stub "Different types of targets on the radar") | A guided munition is homing on the player's vehicle | ammo [weaponLockSystem](A3_Targeting_config_reference#weaponLockSystem "A3 Targeting config reference") *matches*  vehicle [incomingMissileDetectionSystem](A3_Targeting_config_reference#incomingMissileDetectionSystem "A3 Targeting config reference") |

## Configuration

The following properties of Ammo, Weapon and Vehicle can use basically any [bitmask value](https://forums.bistudio.com/topic/189734-targeting-improvements/page-13#entry3062179) (See also [BIS_fnc_bitflagsCheck](BIS_fnc_bitflagsCheck "BIS fnc bitflagsCheck")).

BI uses the following convention

|  | ammo | ammo (countermeasure) | weapon | vehicle | |
| --- | --- | --- | --- | --- | --- |
| System | [weaponLockSystem](A3_Targeting_config_reference#weaponLockSystem "A3 Targeting config reference") | [weaponLockSystem](A3_Targeting_config_reference#weaponLockSystem "A3 Targeting config reference") | [weaponLockSystem](A3_Targeting_config_reference#weaponLockSystem_2 "A3 Targeting config reference") | [lockDetectionSystem](A3_Targeting_config_reference#lockDetectionSystem "A3 Targeting config reference") | [incomingMissileDetectionSystem](A3_Targeting_config_reference#incomingMissileDetectionSystem "A3 Targeting config reference") |
| 0 - N/A | Checked | Checked | Checked | Checked | Checked |
| 1 - Visual | Checked | Checked | Checked | Unchecked | Unchecked |
| 2 - IR | Checked | Checked | Checked | Unchecked | Unchecked |
| 4 - Laser | Checked | Checked | Checked | Checked | Unchecked |
| 8 - Radar | Checked | Checked | Checked | Checked | Checked |
| 16 - Missile | Checked | Unchecked | Unchecked | Unchecked | Checked |

## Related

* [CfgAmmo](CfgAmmo_Config_Reference "CfgAmmo Config Reference")
* [CfgWeapons](CfgWeapons_Config_Reference "CfgWeapons Config Reference")
* [CfgVehicles](CfgVehicles_Config_Reference "CfgVehicles Config Reference")
* [Arma 3: Sensors](Arma_3__Sensors "Arma 3: Sensors")
* [Arma 3: Targeting](Arma_3__Targeting "Arma 3: Targeting")
* [A3 Targeting config reference](A3_Targeting_config_reference "A3 Targeting config reference")
* [Sensor Overhaul thread](https://forums.bistudio.com/topic/200467-jets-sensor-overhaul/)
* [Targeting thread](https://forums.bistudio.com/topic/189734-targeting-improvements/page-13#entry3062179)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Countermeasures&oldid=364265>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")