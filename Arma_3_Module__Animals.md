From Bohemia Interactive Community

(Redirected from [Arma 3 Module: Animals](index "Arma 3 Module: Animals"))  

Category: [Arma 3: Editor Modules](offline_stub "Category:Arma 3: Editor Modules")

[![AnimalsModule.png](/wikidata/images/2/29/AnimalsModule.png)](offline_stub)

Creates a group of animals and handles their basic behavior. Deleting the module will delete animals as well.

## Parameters

### Species

Determines the animal spawned by the module.

1. Sheep
2. Goats
3. Poultry
4. Seagulls
5. Butterflies

### Count

The number of animals spawned. Caution: Too high of a number will overload the engine and possibly cause it to crash, or otherwise run very poorly.

## Synching Diagram

[![AnimalsModuleInfo1.png](/wikidata/images/3/3d/AnimalsModuleInfo1.png)](offline_stub) [![AnimalsModuleInfo2.png](/wikidata/images/e/ed/AnimalsModuleInfo2.png)](offline_stub)

## Module Variables

All variable associated with this module. found with [allVariables](allVariables "allVariables"), accessed using

_module <getVariable> "variableName";

1. "BIS_fnc_moduleexecute_activate"
   * [Boolean](Boolean "Boolean")
2. "BIS_fnc_moduleinit_iscuratorplaced"
   * [Boolean](Boolean "Boolean")
3. "BIS_fnc_moduleinit_status"
   * [Boolean](Boolean "Boolean")
4. "count"
   * [Number](Number "Number")
5. "BIS_fnc_initmodules_activate"
   * [Boolean](Boolean "Boolean")
6. "BIS_fnc_initmodules_priroty"
   * [Number](Number "Number")
7. "type"
   * [String](String "String") - Class name of chosen animal. Example: *"Sheep_random_F"*
8. "animals"
   * [Array](Array "Array") - Array of every animal ([Object](Object "Object")) Spawned by this module. Example: *Agent 0x8a3282c0*

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Module:_Animals&oldid=328782>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editor Modules](offline_stub "Category:Arma 3: Editor Modules")