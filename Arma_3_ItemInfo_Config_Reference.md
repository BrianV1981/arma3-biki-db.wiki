(Redirected from [Arma 3 ItemInfo Config Reference](offline_stub "Arma 3 ItemInfo Config Reference"))  

Categories: [Stubs](offline_stub "Category:Stubs")[Arma 3: Reference Lists](offline_stub "Category:Arma 3: Reference Lists")

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=Arma_3:_ItemInfo_Config_Reference&action=edit).*

ⓘ

Note that this is the relevant page for Arma 3 ItemInfo configuration. Implementations for older Arma titles differ somewhat, but are irrelevant for Arma 3.

## ItemInfo

### A

#### allowedSlots[]

Used with
:   All items other than Weapons

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

Default
:   {}

Description
:   Parameter which defines which cargo slots an item is allowed in. [*[citation needed](offline_stub "Template:cn")*]

```
allowedSlots[] = 
{
    605, // Headgear
    701, // Vest
    801, // Uniform
    901  // Backpack
};
```

#### alternativeFire

Used with
:   Muzzle attachments

Type
:   [String](TokenNameValueTypes#strings-tokennamevaluetypes)

Default
:   "Zasleh2"

#### AmmoCoef

Used with
:   Muzzle attachments

Type
:   Class

Description
:   Contains a number coefficients applied when firing with the muzzle attached

##### artilleryDispersionCoef =

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to weaponMode artilleryDispersion property

##### dispersionCoef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to [ModeClass dispersion](CfgWeapons_Config_Reference#dispersion3d0002-cfgweapons-config-reference) property

##### fireLightCoef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to [fireLightIntensity](CfgWeapons_Config_Reference#firelightintensity3d0012-cfgweapons-config-reference) weapon property

##### min/mid/maxRange...Coef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficients applied to [corresponding](CfgWeapons_Config_Reference#min2fmid2fmaxrange-cfgweapons-config-reference) weapon properties

```
minRangeCoef = 1.0;
minRangeProbabCoef = 1.0;
midRangeCoef = 1.0;
midRangeProbabCoef = 1.0;
maxRangeCoef = 1.0;
maxRangeProbabCoef = 1.0;
```

##### recoilCoef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to weapon recoil

##### recoilProneCoef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to weapon recoil when prone

### C

#### containerClass

Used with
:   Uniforms, Vests, Backpacks

Type
:   [String](TokenNameValueTypes#strings-tokennamevaluetypes)

Default
:   "Supply0"

Description
:   Capacity of a container, corresponding to SupplyXX CfgVehicles classes.

The classes for various capacity are already defined in the game config, so in most cases, SupplyXX can be used with XX replaced by the desired capacity value. The defined capacities are 0–10, then 10–250 with an increment of 10, then 300, 350, 380, 400, 420, 440, 450, 480, and 500. Should another value be needed, it is defined in cfgVehicles as follows:

```
/// New Supply definition ///

class cfgVehicles
{
	class ContainerSupply;
	class SupplyXX : ContainerSupply		// The class name does not really matter, but for clarity, it should be SupplyXX, where XX is the desired capacity value.
	{
		maximumLoad = XX;				// Replace XX with the desired capacity value.
	};
};
```

### D

#### deployedPivot

Used with
:   Bipod attachments

Type
:   [String](TokenNameValueTypes#strings-tokennamevaluetypes)

Default
:   "bipod"

### F

#### FlashLight

Used with
:   Flashlight attachments

Type
:   Class

Description
:   Defines flashlight parameters

##### ambient[]

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

```
ambient[] = {0.9,0.81,0.7}; // acc_flashlight
```

##### Attenuation

Type
:   Subclass

###### start

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)[*[citation needed](offline_stub "Template:cn")*]

```
start = 0; // acc_flashlight
```

###### constant

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

```
constant = 0.5; // acc_flashlight
```

###### linear

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

```
linear = 0.1; // acc_flashlight
```

###### quadratic

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

```
quadratic = 0.2; // acc_flashlight
```

###### hardLimitStart

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
hardLimitStart = 27; // acc_flashlight
```

###### hardLimitEnd

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
hardLimitEnd = 34; // acc_flashlight
```

##### color[]

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

```
color[] = {180,160,130}; // acc_flashlight
```

##### coneFadeCoef

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)[*[citation needed](offline_stub "Template:cn")*]

```
coneFadeCoef  = 8.0; // acc_flashlight
```

##### dayLight

Type
:   [Boolean](TokenNameValueTypes#boolean-tokennamevaluetypes)

```
dayLight = false; // acc_flashlight
```

##### direction

Type
:   [String](TokenNameValueTypes#strings-tokennamevaluetypes)

Description
:   Direction proxy name

```
direction = "flash"; // acc_flashlight
```

##### flareMaxDistance

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
flareMaxDistance = 100; // acc_flashlight
```

##### flareSize

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

```
flareMaxDistance = 1.4; // acc_flashlight
```

##### innerAngle

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
innerAngle = 5; // acc_flashlight
```

##### intensity

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
intensity = 100; // acc_flashlight
```

##### outerAngle

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

```
outerAngle = 100; // acc_flashlight
```

##### position

Type
:   [String](TokenNameValueTypes#strings-tokennamevaluetypes)

Description
:   Source position proxy name

```
position = "flash dir"; // acc_flashlight
```

##### scale[]

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

```
scale[] = {0}; // acc_flashlight
```

##### size

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)[*[citation needed](offline_stub "Template:cn")*]

```
size = 1; // acc_flashlight
```

##### useFlare

Type
:   [Boolean](TokenNameValueTypes#boolean-tokennamevaluetypes)

```
useFlare = true; // acc_flashlight
```

### H

#### hasBipod

Used with
:   Bipod attachments

Type
:   [Boolean](TokenNameValueTypes#boolean-tokennamevaluetypes)

Default
:   false

#### hiddenSelections[]

Used with
:   Headgear, Vests,

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

Default
:   {}

#### HitpointsProtectionInfo

Used with
:   Headgear, Vests, Uniforms

Type
:   Class

Description
:   See [Arma 3: Soldier Protection](Arma_3__Soldier_Protection "Arma 3: Soldier Protection")

### M

#### magazineCoef

Used with
:   Muzzle attachments

Type
:   Class

Description
:   Contains a coefficients applied when firing with the muzzle attached

##### initSpeed

Type
:   [Float](TokenNameValueTypes#floats-tokennamevaluetypes)

Default
:   1.0

Description
:   Coefficient applied to [CfgMagazines initSpeed](CfgMagazines_Config_Reference#initspeed3d900-cfgmagazines-config-reference) when firing.

#### mass

Used with
:   All items (including Weapons)

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

Default
:   0

Description
:   Property defining how much an item weighs and how much inventory space it will use.

```
mass = 8;  // FirstAidKit
mass = 30; // H_HelmetB
mass = 40; // U_B_CombatUniform_mcam
mass = 80; // V_PlateCarrier1_rgr
mass = 80; // ToolKit
```

#### [modelOptics](CfgWeapons_Config_Reference#modeloptics3d225bp3d5d22-cfgweapons-config-reference)

Used with
:   Optic attachments

Type
:   [Array](TokenNameValueTypes#arrays-tokennamevaluetypes)

Default
:   {}

#### modelSides[]

#### mountAction

#### MuzzleCoef

#### muzzleEnd

### O

#### opticType

Used with
:   Optics

Type
:   [Integer](TokenNameValueTypes#integers-tokennamevaluetypes)

Default
:   0

Description
:   Parameter which defines opticType of given optics. It is used together [requiredOpticType](CfgWeapons_Config_Reference#requiredoptictype3d-1-cfgweapons-config-reference) to create additional fire modes with higher engagement ranges

opticType = 1 is typically assigned for optics with magnification level between 2.5 - 5x

opticType = 2 is typically used for scopes with high magnification (>5x)

#### OpticsModes

### P

#### priority

### S

#### soundBipod...

#### soundTypeIndex

### T

#### type

### U

#### uniformClass

#### uniformModel

#### unmountAction

### Z

#### zeroingSound[]

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_ItemInfo_Config_Reference&oldid=373234>"

[Categories](offline_stub "Special:Categories"):

* [Stubs](offline_stub "Category:Stubs")
* [Arma 3: Reference Lists](offline_stub "Category:Arma 3: Reference Lists")