From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.04") [1.04](offline_stub "Category:Introduced with Arma 2 version 1.04")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the [unlocalized](localize "localize") text value of a side or an object's/group's side.

    |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Side | [east](east "east") / [opfor](opfor "opfor") | [west](west "west") / [blufor](blufor "blufor") | [resistance](resistance "resistance") / [independent](independent "independent") | [civilian](civilian "civilian") | [sideUnknown](sideUnknown "sideUnknown") | [sideEnemy](sideEnemy "sideEnemy") | [sideFriendly](sideFriendly "sideFriendly") | [sideLogic](sideLogic "sideLogic") | [sideEmpty](sideEmpty "sideEmpty") | [sideAmbientLife](sideAmbientLife "sideAmbientLife") |
    | Result | "East" | "West" | "Resistance" | "Civilian" | "Unknown" | | | | | |

    ⓘ

    *WF* stands for **Warfare**, an [Armed Assault](Warfare_1_-_Editing_Guide "Warfare 1 - Editing Guide")/[Arma 2](Warfare_2_Manual "Warfare 2 Manual") official game mode.

Groups:
:   [Sides](offline_stub "Category:Command Group: Sides")[Localization](offline_stub "Category:Command Group: Localization")

### Syntax

Syntax:
:   WFSideText value

Parameters:
:   value: [Object](Object "Object"), [Group](Group "Group") or [Side](Side "Side")

Return Value:
:   [String](String "String") - unlocalized side text value

### Examples

Example 1:
:   WFSideText <player>;

Example 2:
:   WFSideText <group> <player>;

Example 3:
:   WFSideText <west>;

### Additional Information

See also:
:   [side](side "side") [localize](localize "localize") [isLocalized](isLocalized "isLocalized")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=WFSideText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=WFSideText&oldid=352213>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.04](offline_stub "Category:Introduced with Arma 2 version 1.04")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")
* [Command Group: Localization](offline_stub "Category:Command Group: Localization")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")