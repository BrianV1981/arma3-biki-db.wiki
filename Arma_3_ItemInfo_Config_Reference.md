From Bohemia Interactive Community

(Redirected from [Arma 3 ItemInfo Config Reference](index "Arma 3 ItemInfo Config Reference"))  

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
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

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
:   [String](TokenNameValueTypes#Strings "TokenNameValueTypes")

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
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to weaponMode artilleryDispersion property

##### dispersionCoef

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to [ModeClass dispersion](CfgWeapons_Config_Reference#dispersion.3D0.002 "CfgWeapons Config Reference") property

##### fireLightCoef

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to [fireLightIntensity](CfgWeapons_Config_Reference#fireLightIntensity.3D0.012 "CfgWeapons Config Reference") weapon property

##### min/mid/maxRange...Coef

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficients applied to [corresponding](CfgWeapons_Config_Reference#min.2Fmid.2FmaxRange... "CfgWeapons Config Reference") weapon properties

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
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to weapon recoil

##### recoilProneCoef

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to weapon recoil when prone

### C

#### containerClass

Used with
:   Uniforms, Vests, Backpacks

Type
:   [String](TokenNameValueTypes#Strings "TokenNameValueTypes")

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
:   [String](TokenNameValueTypes#Strings "TokenNameValueTypes")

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
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

```
ambient[] = {0.9,0.81,0.7}; // acc_flashlight
```

##### Attenuation

Type
:   Subclass

###### start

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")[*[citation needed](offline_stub "Template:cn")*]

```
start = 0; // acc_flashlight
```

###### constant

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
constant = 0.5; // acc_flashlight
```

###### linear

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
linear = 0.1; // acc_flashlight
```

###### quadratic

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
quadratic = 0.2; // acc_flashlight
```

###### hardLimitStart

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
hardLimitStart = 27; // acc_flashlight
```

###### hardLimitEnd

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
hardLimitEnd = 34; // acc_flashlight
```

##### color[]

Type
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

```
color[] = {180,160,130}; // acc_flashlight
```

##### coneFadeCoef

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")[*[citation needed](offline_stub "Template:cn")*]

```
coneFadeCoef  = 8.0; // acc_flashlight
```

##### dayLight

Type
:   [Boolean](TokenNameValueTypes#Boolean "TokenNameValueTypes")

```
dayLight = false; // acc_flashlight
```

##### direction

Type
:   [String](TokenNameValueTypes#Strings "TokenNameValueTypes")

Description
:   Direction proxy name

```
direction = "flash"; // acc_flashlight
```

##### flareMaxDistance

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
flareMaxDistance = 100; // acc_flashlight
```

##### flareSize

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

```
flareMaxDistance = 1.4; // acc_flashlight
```

##### innerAngle

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
innerAngle = 5; // acc_flashlight
```

##### intensity

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
intensity = 100; // acc_flashlight
```

##### outerAngle

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

```
outerAngle = 100; // acc_flashlight
```

##### position

Type
:   [String](TokenNameValueTypes#Strings "TokenNameValueTypes")

Description
:   Source position proxy name

```
position = "flash dir"; // acc_flashlight
```

##### scale[]

Type
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

```
scale[] = {0}; // acc_flashlight
```

##### size

Type
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")[*[citation needed](offline_stub "Template:cn")*]

```
size = 1; // acc_flashlight
```

##### useFlare

Type
:   [Boolean](TokenNameValueTypes#Boolean "TokenNameValueTypes")

```
useFlare = true; // acc_flashlight
```

### H

#### hasBipod

Used with
:   Bipod attachments

Type
:   [Boolean](TokenNameValueTypes#Boolean "TokenNameValueTypes")

Default
:   false

#### hiddenSelections[]

Used with
:   Headgear, Vests,

Type
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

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
:   [Float](TokenNameValueTypes#Floats "TokenNameValueTypes")

Default
:   1.0

Description
:   Coefficient applied to [CfgMagazines initSpeed](CfgMagazines_Config_Reference#initSpeed.3D900 "CfgMagazines Config Reference") when firing.

#### mass

Used with
:   All items (including Weapons)

Type
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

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

#### [modelOptics](CfgWeapons_Config_Reference#modelOptics.3D.22.5B.p3d.5D.22 "CfgWeapons Config Reference")

Used with
:   Optic attachments

Type
:   [Array](TokenNameValueTypes#Arrays "TokenNameValueTypes")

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
:   [Integer](TokenNameValueTypes#Integers "TokenNameValueTypes")

Default
:   0

Description
:   Parameter which defines opticType of given optics. It is used together [requiredOpticType](CfgWeapons_Config_Reference#requiredOpticType.3D-1 "CfgWeapons Config Reference") to create additional fire modes with higher engagement ranges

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