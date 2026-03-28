(Redirected from [Enfusion Blender Tools: Import/Export ASC Elevation](index "Enfusion Blender Tools: Import/Export ASC Elevation"))  

Category: [Arma Reforger](offline_stub "Category:Arma Reforger")/[Modding](offline_stub "Category:Arma Reforger/Modding")/[Official Tools](offline_stub "Category:Arma Reforger/Modding/Official Tools")/[Enfusion Blender Tools](offline_stub "Category:Arma Reforger/Modding/Official Tools/Enfusion Blender Tools")/[Tutorials](offline_stub "Category:Arma Reforger/Modding/Official Tools/Enfusion Blender Tools/Tutorials")

[![](_wikidata_images_thumb_3_39_armareforger-ebt_asc_file_import_example.png_800px-armareforger-ebt_asc_file_import_example.png)](offline_stub)

Example of procedural terrain editing by sticking terrain vertices to a complex shape and then result imported in World Editor

This feature allows to import an [ESRI asc grid](https://en.wikipedia.org/wiki/Esri_grid) format into Blender as regular grid mesh as well as to export regular grid mesh back to ASC file (and import it in World Editor).

ⓘ

This tool is a very simplistic implementation that imports the whole file at once; therefore, depending on grid resolution, operations may take some time.

## Import ASC File

[![armareforger-ebt asc file import menu.png](_wikidata_images_3_38_armareforger-ebt_asc_file_import_menu.png)](offline_stub)

In the Enfusion Blender Tools menu, use **Import > ASC elevation**.

Once the import is done, Min/Max elevation and Elevation range information is printed out in the Info log.

[![armareforger-ebt asc file info log.png](_wikidata_images_thumb_0_04_armareforger-ebt_asc_file_info_log.png_600px-armareforger-ebt_asc_file_info_log.png)](offline_stub)

## Export ASC File

[![armareforger-ebt asc file export menu.png](_wikidata_images_4_4e_armareforger-ebt_asc_file_export_menu.png)](offline_stub)

Select the terrain object first, then in the BT menu use **Export > Terrain to ASC**.

Once the export is done, *Min/Max elevation* and *Elevation range* info is printed out in Info editor.

## Elevation Modification

[![armareforger-ebt asc file good bad modification.png](_wikidata_images_thumb_6_60_armareforger-ebt_asc_file_good_bad_modification.png_400px-armareforger-ebt_asc_file_good_bad_modification.png)](offline_stub)

The elevation of an imported terrain mesh can be modified in various ways in Blender, e.g via Edit/Sculpt mode or by using procedural approaches.

Terrain mesh is represented as a regular grid and must remain as such after any modifications are done to mesh, otherwise elevation changes can appear in a slightly shifted position.

### Edit Mode

In **Edit** mode, the safest way to prevent such issue is to only shift vertices in the vertical axis by dragging the gizmo's blue arrow which locks movement to Z (vertical) axis.

[![armareforger-ebt asc file edit mode.png](_wikidata_images_thumb_c_c6_armareforger-ebt_asc_file_edit_mode.png_400px-armareforger-ebt_asc_file_edit_mode.png)](offline_stub)

### Sculpt Mode

In **Sculpt** mode, user can prevent vertices shifting in horizontal plane by locking the X and Y axis in the following menu:

[![armareforger-ebt asc file sculpt mode.png](_wikidata_images_thumb_6_62_armareforger-ebt_asc_file_sculpt_mode.png_800px-armareforger-ebt_asc_file_sculpt_mode.png)](offline_stub)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_Reforger:Enfusion_Blender_Tools:_Import/Export_ASC_Elevation&oldid=370940>"

[Category](offline_stub "Special:Categories"):

* [Arma Reforger/Modding/Official Tools/Enfusion Blender Tools/Tutorials](offline_stub "Category:Arma Reforger/Modding/Official Tools/Enfusion Blender Tools/Tutorials")