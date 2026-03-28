From Bohemia Interactive Community

(Redirected from [Arma 3: Sound: EnvironmentVariables](index "Arma 3: Sound: EnvironmentVariables"))  

Category: [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")

## Sound Controllers

Sound controllers deliver data from the engine in real time which makes them perfect to control volumes and frequencies of sounds. If you want to monitor sound controllers, you can use these functions:

| Command | Usable On |
| --- | --- |
| [getAllSoundControllers](getAllSoundControllers "getAllSoundControllers") | Vehicles |
| [getSoundController](getSoundController "getSoundController") |
| [getSoundControllerResult](getSoundControllerResult "getSoundControllerResult") |
| [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers") | Positions |
| [getEnvSoundController](getEnvSoundController "getEnvSoundController") |
| [getAllEnv3DSoundControllers](getAllEnv3DSoundControllers "getAllEnv3DSoundControllers") | Environmental objects |
| [getEnv3DSoundController](getEnv3DSoundController "getEnv3DSoundController") |
| [allEnv3DSoundSources](allEnv3DSoundSources "allEnv3DSoundSources") |

Also look at this [forum post](https://forums.bistudio.com/topic/187202-arma-3-sound-modding-101/?p=3049207) for a video showcase and a great and simple to use example mission.

| Sound Controller | Description / Notes | type/range of value | Usable in EnvSounds | CfgWeapons | CfgAmmo | CfgVehicles (Land) | CfgVehicles (Helicopter) | CfgVehicles (Plane) | CfgVehicles (Ship) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| interior | Surface texture name below character character starts with int_, character is inside building (time based transition, 0.8s) | <0;1> |  | Checked | Unchecked |  |  |  |  |
| houses | local density of object type “building”, derived from map | <0;1> | Checked | Checked | Checked |  |  |  |  |
| meadow | derived from map - probably outdated: getAllEnvSoundControllers returns meadows (A3 1.80) | <0;1> | Checked |  |  |  |  |  |  |
| meadows | derived from map | <0;1> |  | Checked | Checked |  |  |  |  |
| forest | local density of trees, derived from map | <0;1> | Checked | Checked | Checked |  |  |  |  |
| trees | local density of trees (different settings), derived from map | <0;1> | Checked | Checked | Checked |  |  |  |  |
| sea | derived from map | <0;1> | Checked | Checked | Checked |  |  |  |  |
| **windy** | ambient map wind intensity (soundSetEnvironment). See [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers") | <0;1> | Checked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked |
| **wind** | wind intensity. See [getAllEnv3DSoundControllers](getAllEnv3DSoundControllers "getAllEnv3DSoundControllers") | <0;1> | Unchecked | Unchecked |  | Checked | Checked | Checked |  |
| rain | rain intensity. This controller is zeroed for all types when snow = true in RainParticles config | <0;1> | Checked | Unchecked |  | Checked | Checked | Checked |  |
| fog | fog intensity | <0;1> | Unknown | Unknown |  | Unknown | Unknown | Unknown |  |
| daytime | relative daytime (0 = midnight, 0.5 = noon) | <0;1> | Checked |  |  |  |  |  |  |
| night | night time with transitions at ~17:30-18:00 and 07:00 – 07:15 | <0;1> | Checked | Unchecked |  |  |  |  |  |
| rainDrops | Rain drop sound occlusion. How much the rain drops can be heard, 1 no occlusion 0 full occlusion. If 'snow' is set to true, rainDrops is 0 (3D Env controllers) | <0;1> | Checked |  |  |  |  |  |  |
| altitudeGround | ground altitude | m | Checked | Unchecked |  |  |  |  |  |
| altitudeSea | sea level altitude | m | Checked |  |  |  |  |  |  |
| coast | precise sea shore detection, calculation includes high above sea level (~50m) | <0;1> | Checked | Unchecked | Unchecked |  |  |  |  |
| waterDepth | sea depth - not available as EnvSoundController (A3 1.80) | m | Checked | Unchecked |  | Checked |  |  |  |
| distance | distance to player? | m | Unknown |  |  |  |  |  |  |
| shooting | firefight detection, 1 = no firefight, value is divided by 2 with every shot | <0;1> | Checked |  |  |  |  |  |  |
| deadBody | presense of dead body (~10m) | <0;1> | Checked | Unchecked |  |  |  |  |  |
| rpm | actual rpm of the vehicle engine | rpm |  |  |  | Checked | Checked | Checked |  |
| randomizer | generates random number between 0 and 1 (once per live of instance) | <0;1> |  |  |  | Checked | Checked | Checked |  |
| speed | actual speed of the vehicle | m/s |  |  |  | Checked | Checked | Checked |  |
| thrust | thrust of the vehicle engine (acceleration) | <0;1> |  |  |  | Checked | Checked | Checked |  |
| camPos | position of camera (0 = internal, 1 = external) | <0;1> |  |  |  | Checked | Checked | Checked |  |
| playerPos | position of player within the vehicle (0 = front, 1 = Passenger) | <0;1> |  |  |  | Checked | Checked | Checked |  |
| engineOn | state of vehicle engine | 0/1 |  |  |  | Checked | Checked | Checked |  |
| angVelocity | speed of rotation (in all axes) |  |  |  |  | Checked | Checked | Checked |  |
| gmeterZ | accelleration meter |  |  |  |  | Checked | Checked | Checked |  |
| roughness | roughness of surface (0 = "glass") |  |  |  |  | Checked |  |  |  |
| dustness | roughness of surface (0 = no dust) |  |  |  |  | Checked |  |  |  |
| damper0 | dampers |  |  |  |  | Checked |  |  |  |
| rock | surface type |  |  |  |  | Checked |  |  |  |
| sand | surface type |  |  |  |  | Checked |  |  |  |
| grass | surface type |  |  |  |  | Checked |  |  |  |
| mud | surface type |  |  |  |  | Checked |  |  |  |
| gravel | surface type |  |  |  |  | Checked |  |  |  |
| asphalt | surface type |  |  |  |  | Checked |  |  |  |
| water | surface type |  |  |  |  |  | Checked | Checked | Checked |
| latSlip |  |  |  |  |  | Checked |  |  |  |
| latSlipDrive |  |  |  |  |  | Checked |  |  |  |
| longSlip |  |  |  |  |  | Checked |  |  |  |
| longSlipDrive |  |  |  |  |  | Checked |  |  |  |
| lateralMovement |  |  |  |  |  | Checked | Checked | Checked |  |
| machCone | only for Jets, makes sure sound is within machCone, if not -> sound will be silent | <0;1> |  |  |  |  |  | Checked |  |
| gear |  |  |  |  |  |  |  | Checked |  |
| flaps |  |  |  |  |  |  |  | Checked (buggy) |  |
| envelope |  |  |  |  |  |  | Checked |  |  |
| rotorThrust |  |  |  |  |  |  | Checked |  |  |
| rotorSpeed |  |  |  |  |  |  | Checked |  |  |
| rotorDamage |  |  |  |  |  |  | Checked |  |  |
| motorDamage |  |  |  |  |  |  | Checked |  |  |
| transmissionDamage |  |  |  |  |  |  | Checked |  |  |
| slingLoadActive |  |  |  |  |  |  | Checked |  |  |
| scrubLand | object is scrubbing terrain |  |  |  |  |  | Checked | Checked (VTOL,UAV) | Checked |
| scrubObject | object is scrubbing another object (vehicle ↔ vehicle) |  |  |  |  |  | Checked |  |  |
| scrubTree | object is scrubbing object type: tree |  |  |  |  |  | Checked | Checked (VTOL) |  |
| scrubBuilding | object is scrubbing object type: building |  |  |  |  |  | Checked | Checked (VTOL,UAV) |  |
| scrubArmor | object is scrubbing armored vehicle (tank) |  |  |  |  |  | Checked |  |  |
| yearTime | Time of the year in 0..1 range      *(Since Arma 3 v2.07.148385)* | [0,1[ | Checked |  |  |  |  |  |  |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") ambientTemp | Ambient air temperature, see [ambientTemperature](ambientTemperature "ambientTemperature") | min..max world temperature in Celsius | Checked |  |  |  |  |  |  |
| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") snow | 1 if "RainParticle" config 'snow' = true, 0 if false. When snow is 1, 'rainDrops' is 0 | 1 or 0 | Checked |  |  |  |  |  |  |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Sound:_SoundControllers&oldid=373068>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")