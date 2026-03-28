From Bohemia Interactive Community

Category: [Eden Editor: Asset Types](offline_stub "Category:Eden Editor: Asset Types")

A comment is an annotation in the scenario. It is a virtual entity which only exists in the editor and has no effect on the scenario playthrough.

## Placing Comments

To place a comment, click the **right mouse button** on an empty space and select the **Place Comment** option. This will create the comment and open its [attributes editing window](Eden_Editor__Entity_Attributes "Eden Editor: Entity Attributes"), where you can set a title and a tooltip.

[![3den comment.gif](/wikidata/images/8/86/3den_comment.gif)](offline_stub)

## Editing Comments

A comment can be edited like any other entity. You can drag it around, copy and paste it, move it to layers, delete it, etc. It can also be saved to [custom compositions](Eden_Editor__Custom_Composition "Eden Editor: Custom Composition"), where it can help explain some aspects of the composition.

## Attributes

| Info | | | [Development](Eden_Editor__Setting_Attributes "Eden Editor: Setting Attributes") | |
| --- | --- | --- | --- | --- |
| Name | Category | Description | Property | Type |
| **Title** | Init | Text displayed above the comment icon. | Name | [String](String "String") |
| **Tooltip** | Init | Text displayed as a tooltip when hovering over the comment icon. | Description | [String](String "String") |
| **Position** | Init | World coordinates in meters. X goes from West to East, Y from South to North and Z is height above sea level. | position | [Position3D](Position#Introduction "Position") |
| **Rotation** | Init | Local rotation in degrees. X is pitch, Y is roll and Z is yaw. | rotation | [Number](Number "Number") |

Retrieved from "<https://community.bistudio.com/wiki?title=Eden_Editor:_Comment&oldid=376480>"

[Category](offline_stub "Special:Categories"):

* [Eden Editor: Asset Types](offline_stub "Category:Eden Editor: Asset Types")