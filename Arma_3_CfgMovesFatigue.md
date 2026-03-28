From Bohemia Interactive Community

(Redirected from [Arma 3 CfgMovesFatigue](index "Arma 3 CfgMovesFatigue"))  

Category: [Arma 3: Reference Lists](offline_stub "Category:Arma 3: Reference Lists")

## Introduction

See [CfgVehicles Config Reference Introduction](CfgVehicles_Config_Reference "CfgVehicles Config Reference") or [Arma 3 Stamina](Arma_3_Stamina "Arma 3 Stamina") for functionality description.

**This class is defined in base soldier class so all soldiers in vanilla game have the same Stamina behavior. However it can be defined for each soldier class separately if desired.**

## Alphabetical Order

### A

#### aimPrecisionSpeedCoef

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
aimPrecisionSpeedCoef	= 5;	//aimPrecision adjusting rate coefficient between two animation states with different aimPrecision parameter value
```

### S

#### staminaCooldown

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
staminaCooldown = 10; //when you run out of stamina the sprinting is disabled for this duration
```

#### staminaDuration

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
staminaDuration = 60; //total amount of stamina
```

#### staminaRestoration

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
staminaRestoration = 30; //time required for your current stamina pool (total stamina - inventory load) to restore
```

### T

#### terrainDrainSprint

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
terrainDrainSprint = -1; //when terrain gradient disable sprint, this stamina value is added to every animation state (do not stack with following terrain threshold)
```

#### terrainDrainRun

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
terrainDrainRun = -1; //when terrain gradient enable force walk, this stamina value is added to every animation state (do not stack with previous terrain threshold)
```

#### terrainSpeedCoef

[Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
terrainSpeedCoef = 0.9; //when terrain gradient disable sprint, animation speed is multiplied by this value
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_CfgMovesFatigue&oldid=373253>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Reference Lists](offline_stub "Category:Arma 3: Reference Lists")