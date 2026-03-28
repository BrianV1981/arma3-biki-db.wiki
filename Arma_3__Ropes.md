From Bohemia Interactive Community

Categories: [Stubs](offline_stub "Category:Stubs")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=Arma_3:_Ropes&action=edit).*

## Commands

See [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading") command group.

## Config

### Rope Type

A rope stretches and breaks following the formula:

```
const float maxRopeStretchLength = (desiredLength * maxRelLength) + maxExtraLength;
if (currentLength > maxRopeStretchLength) { /* breaks */ };
```

[Config.cpp](Config.cpp "Config.cpp") declaration:

```
class CfgVehicles
{
	class Rope;
	class RopeRabbit : Rope
	{
		maxRelLenght = 1.1;					// "Lenght" is a typo but intentional! Same for maxExtraLenght
		maxExtraLenght = 20;
		springFactor = 0.5;					// higher == less stretchy rope
		segmentType = "RopeSegmentRabbit";	// reference to CfgNonAIVehicles' class
		torqueFactor = 0.5;
		dampingFactor[] = {1.0,2.5,1.0};
		model = "\A3\Animals_F\rabbit\rabbit_F.p3d";
	};
};

class CfgNonAIVehicles
{
	class RopeSegmentRabbit
	{
		scope = 2;
		displayName = "";
		simulation = "ropesegment";
		autocenter = 0;
		animated = 0;
		model = "\A3\Animals_F\rabbit\rabbit_F.p3d";
	};
};
```

### Rope End

TBD

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Ropes&oldid=308381>"

[Categories](offline_stub "Special:Categories"):

* [Stubs](offline_stub "Category:Stubs")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")