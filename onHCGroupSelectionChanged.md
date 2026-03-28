From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Defines an action performed when [high command](High_Command "High Command") group selection has been changed.  
    Command receives 2 variables:

    * _group: [Group](Group "Group") - last selected/deselected group
    * _isSelected: [Boolean](Boolean "Boolean") - new selection state of the specific group

    The code is executed on every [hc](High_Command "High Command") group selection change until it is replaced or removed (see [Example 3](#Example_3)).

    ⚠

    Using the command again will **overwrite** the previously set code.

    ⓘ

    Since Arma 3 v1.58 a stackable version of this EH is available: [HCGroupSelectionChanged](Arma_3__Mission_Event_Handlers#HCGroupSelectionChanged "Arma 3: Mission Event Handlers")

Groups:
:   [High Command](offline_stub "Category:Command Group: High Command")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   onHCGroupSelectionChanged code

Parameters:
:   code: [String](String "String") or [Code](Code "Code")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   onHCGroupSelectionChanged {
    <if> (_isSelected) <then>
    {
    <hint> <format> ["Group %1 has been selected.", _group];
    }
    <else>
    {
    <hint> <format> ["Group %1 has been deselected.", _group];
    };
    };

Example 2:
:   onHCGroupSelectionChanged "player globalChat 'HC group selection has been changed.';";

Example 3:
:   Remove event handler:

    onHCGroupSelectionChanged "";
    // or
    onHCGroupSelectionChanged {};

### Additional Information

See also:
:   [High Command](High_Command "High Command") [hcAllGroups](hcAllGroups "hcAllGroups") [hcGroupParams](hcGroupParams "hcGroupParams") [hcLeader](hcLeader "hcLeader") [hcRemoveAllGroups](hcRemoveAllGroups "hcRemoveAllGroups") [hcRemoveGroup](hcRemoveGroup "hcRemoveGroup") [hcSelected](hcSelected "hcSelected") [hcSelectGroup](hcSelectGroup "hcSelectGroup") [hcSetGroup](hcSetGroup "hcSetGroup") [hcShowBar](hcShowBar "hcShowBar") [hcShownBar](hcShownBar "hcShownBar") [onCommandModeChanged](onCommandModeChanged "onCommandModeChanged")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=onHCGroupSelectionChanged&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=onHCGroupSelectionChanged&oldid=369345>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: High Command](offline_stub "Category:Command Group: High Command")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")