From Bohemia Interactive Community

# Pattern Brush

[![Pattern CurrentTool.jpg](/wikidata/images/9/9f/Pattern_CurrentTool.jpg)](offline_stub)

[![Tool Pattern.jpg](/wikidata/images/9/92/Tool_Pattern.jpg)](offline_stub) Pattern brush is tool for inserting a lot of entites quickly on terrain, best example is forest. When the tool is active on terrain it is displayed as yellow circle on terrain. In this circle the entities from selected pattern will be inserted on terrain. Brush size can be changed with ctrl and mouse wheel.

### Paint Mode

#### Overwrite

In this mode the tool will delete already placed pattern on the terrain with the new (selected ) pattern.

#### Addition

Will just add/remove (with alt key holded) entities from selected pattern onto the terrain.

#### Substract

Works only if the brush is used with the same pattern!! With this mode the brush will delete only entities which layers are checked.

### Layers

Only entities from the checked layers will be placed on the terrain. The list of layers can not be modified by users.

### Paterns

List of already defined patterns stored in WorldsPat folder. Here you can select which pattern will be used ( and placed ) on terrain.

#### Example

On picture underneath you can see the yellow circle (how the tools look on terrain ) and what can be done by one click (LMB).
  
[![Pattern Empty.jpg](/wikidata/images/thumb/6/63/Pattern_Empty.jpg/400px-Pattern_Empty.jpg)](offline_stub) [![Pattern Full.jpg](/wikidata/images/thumb/8/86/Pattern_Full.jpg/400px-Pattern_Full.jpg)](offline_stub)

## Create And Edit New Pattern

You can create your own pattern by "File -> New -> Entity pattern" (map type). Don't forget to set proper name. The new pattern is physically created in Folder WorldsPat. The entities into the pattern can be inserted only from Entity Template Manager! If is some pattern is already used on some terrain and than is edited. The changes will not take effect on the terrain edited with that brush before!

* Ground Texture [![Pattern GroundTexture.jpg](/wikidata/images/c/c8/Pattern_GroundTexture.jpg)](offline_stub)

Selecting a proper ground texture can helps realization how the pattern will look on the terrain and not only grey desk.

* Size of Pattern

The size of pattern is not fully variable, but there is enough possibilities.
  
[![Pattern GroundSize.jpg](/wikidata/images/9/99/Pattern_GroundSize.jpg)](offline_stub)

* Example of "Icelands_forest_coniferous_low_main" pattern.

[![Pattern ContentWindow.jpg](/wikidata/images/7/75/Pattern_ContentWindow.jpg)](offline_stub)

Retrieved from "<https://community.bistudio.com/wiki?title=Game_Editor_(Workbench)_Pattern_Brush&oldid=349930>"