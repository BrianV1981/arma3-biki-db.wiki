From Bohemia Interactive Community

Category: [Eden Editor: Asset Types](offline_stub "Category:Eden Editor: Asset Types")

A layer is like a folder that can contain multiple entities of type [object](#Object), [group](#Group), [trigger](#Trigger), [waypoint](#Waypoint), [system](#System) or [marker](#Marker).
They can also contain sub-layers. Layers can be useful in various ways such as:

* Tidying up the editor view while editing by hiding the layers and their entities
* Grouping certain entities together thematically
* Preventing a group of entities from being accidentally edited by disabling transformation
* Dynamically creating the entities within a layer during the scenario

## Creating a layer

There multiple ways to create layers:

1. Select entities in the 3D or map view or the entity list (left panel) and press the *New Layer* button in the entity list
2. Use the [add3DENLayer](add3DENLayer "add3DENLayer") scripting command

ⓘ

Pressing the *New Layer* button without having entities selected will create an empty layer

[![A3 EdenEditor CreateLayer.gif](/wikidata/images/thumb/0/0c/A3_EdenEditor_CreateLayer.gif/512px-A3_EdenEditor_CreateLayer.gif)](offline_stub)

## Deleting a layer

Layers can be deleted by either selecting them in the entity list and pressing the `Del` key or using the *Delete* button in the entity list.

⚠

Deleting a layer will also delete all sub-layers and entities within it!

## Dynamically create layer entities

One advantage of layers is that they can be used to hide or show all entities within the layer dynamically via [scripting](offline_stub "Category:Scripting Topics") during a scenario.

1. Create a layer, name it *NewAO* and add some objects and markers to it.
2. Select all objects in that layer and uncheck *Show Model* and *Enable Simulation* in the attributes. In case of markers, set the *Alpha* value to 0  

   [![A3 EdenEditor HideLayerEntities.gif](/wikidata/images/thumb/b/bb/A3_EdenEditor_HideLayerEntities.gif/512px-A3_EdenEditor_HideLayerEntities.gif)](offline_stub)
3. Preview the scenario
4. All objects and markers will now be invisible
5. Open the [Arma 3: Debug Console](Arma_3__Debug_Console "Arma 3: Debug Console") and execute the following code. If you use want to activate the layer via a trigger, make sure to check the *Server only* checkbox

   <getMissionLayerEntities> "NewAO" <params> ["_objects", "_markers"]; // The command returns an array with two arrays. First array contains all objects, second array contains all makers
   _markers <apply> { [_x](Magic_Variables#x) <setMarkerAlpha> 1; }; // Show all markers
   _objects <apply> { [_x](Magic_Variables#x) <enableSimulationGlobal> <true>; [_x](Magic_Variables#x) <hideObjectGlobal> <false>; }; // Show all entities and enable their simulation

## Attributes

| Info | | | [Development](Eden_Editor__Setting_Attributes "Eden Editor: Setting Attributes") | |
| --- | --- | --- | --- | --- |
| Name | Category | Description | Property | Type |
| **Name** | Init | Name of the layer set in [Eden Editor](offline_stub "Category:Eden Editor") | Name | [String](String "String") |
| **Enable Transformation** | Init | If set to [false](false "false") (unchecked), the layer cannot be modified inside [Eden Editor](offline_stub "Category:Eden Editor"). | Transformation | [Boolean](Boolean "Boolean") |
| **Enable Visibility** | Init | If set to [false](false "false") (unchecked), the layer will not be shown inside [Eden Editor](offline_stub "Category:Eden Editor"). This **will not** affect visibility during the scenario! | Visibility | [Boolean](Boolean "Boolean") |

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Layer&oldid=352005>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Asset Types](offline_stub "Category:Eden Editor: Asset Types")