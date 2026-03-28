From Bohemia Interactive Community

Category: [Operation Flashpoint: Modelling](offline_stub "Category:Operation Flashpoint: Modelling")

## The Problem

This problem may occur for addonmakers in the form of the muzzle flash of a weapon model is visible at all times ingame, and does not simply flash when fired.

## The Solution

This problem has two solutions. You may have to do both.

### Solution 1

Open your model in [Oxygen 2](Oxygen_2 "Oxygen 2") and make sure that the selection [zasleh](zasleh "zasleh") does infact highlight the model part of the muzzle flash on your weapon. Do this in all the [LODs](LOD "LOD").

If in some [LOD](LOD "LOD") the muzzle flash selection does **not** highlight when clicking the [zasleh](zasleh "zasleh") selection, select it on your model, rightclick [zasleh](zasleh "zasleh") in the selections window and select **redefine selection**.

### Solution 2

In your [Config.cpp](Config.cpp "Config.cpp") (for OFP) or [model.cfg](model.cfg "model.cfg") (for Armed Assault), you should include (or already have) a CfgModels class, which includes the weapon name as classes. For instance, your weapon model is named "MyM16A2.p3d", then the CfgModels section should look as following:

```
class CfgModels
{
	class Default {};
	class Weapon : Default {};
	class MyM16A2 : Weapon {};
};
```

This should be inserted into your [Config.cpp](Config.cpp "Config.cpp") (only for Operation Flashpoint) **before** your CfgVehicles or CfgWeapons sections and you have to put it in there **before** [binarizing](Binarize "Binarize") the model.

Retrieved from "<https://community.bistudio.com/wiki?title=Muzzle_Flash_Bug&oldid=351500>"

[Category](offline_stub "Special:Categories"):

* [Operation Flashpoint: Modelling](offline_stub "Category:Operation Flashpoint: Modelling")