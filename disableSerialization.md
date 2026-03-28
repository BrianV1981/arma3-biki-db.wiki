From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Disable saving of script containing this command. After this, the script can work with data types which do not support serialization (UI types).

    ⓘ

    See [Namespace serialization](Namespace#Namespace_serialization "Namespace") for more information.

    ⚠

    **In Arma 2** and up to a certain version of Arma 3, giving a [Display](Display "Display") or [Control](Control "Control") to [spawned](spawn "spawn") code would raise an error due to the usage of the then non-serializable [_this](Magic_Variables#this "Magic Variables") variable. Using disableSerialization or [uiNamespace](uiNamespace "uiNamespace") wouldn't help; the trick here is to pass the argument inside an array:

    _display [=](a___b) <findDisplay> 46;
    _display <spawn> { <hint> <str> [_this](Magic_Variables#this); }; // would raise a serialization error
    [_display] <spawn> { <hint> <str> ([_this](Magic_Variables#this) <select> 0); }; // OK

Groups:
:   [Namespaces](offline_stub "Category:Command Group: Namespaces")[GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   disableSerialization

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   disableSerialization;
    <private> _display [=](a___b) <findDisplay> 46;

### Additional Information

See also:
:   [Display](Display "Display") [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler") [displayRemoveAllEventHandlers](displayRemoveAllEventHandlers "displayRemoveAllEventHandlers") [displayRemoveEventHandler](displayRemoveEventHandler "displayRemoveEventHandler") [uiSleep](uiSleep "uiSleep")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=disableSerialization&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on Jun 19, 2010 - 10:26 (UTC)
:   Can be used to detecting load. Scope with disabled serialization is discontinued after load, even if there's endless loop inside.

    0 <spawn> { disableSerialization; <waitUntil> { <false> }; <hint> "Game was loaded!";};

    Works for all possible load types - loading user save, loading autosave and resuming mission from main menu.
    Use with caution, as it creates an infinite loop, having impact at overall [scripting time](Code_Optimisation#Threads "Code Optimisation").

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 23, 2013 - 02:57 (UTC)
:   If you do not store UI elements ([Display](Display "Display"), [Control](Control "Control")) in variables, you do not need disableSerialization; UI elements are usually returned by scripting commands such as [findDisplay](findDisplay "findDisplay") or passed as params in UI event handler scripts ([displayAddEventHandler](displayAddEventHandler "displayAddEventHandler"), [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler")).
    This code will require disableSerialization:

    disableSerialization;
    _display [=](a___b) <findDisplay> 123;
    _ctrl [=](a___b) _display <displayCtrl> -1;
    _ctrl <ctrlSetText> "LOL";

    This code will not:

    <findDisplay> 123 <displayCtrl> -1 <ctrlSetText> "LOL";

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on Jun 25, 2017 - 18:15 (UTC)
:   In Arma 3 1.74, a scripted FSM is somehow incompatible with disableSerialization.  
    As a workaround, store a display inside an array. Example:

    _display [=](a___b) [<findDisplay> idd];

Retrieved from "<https://community.bistudio.com/wiki?title=disableSerialization&oldid=369064>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")