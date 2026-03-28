From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns gear slot item name.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")[GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   gearSlotData control

Parameters:
:   control: [Control](Control "Control") - CT_ITEMSLOT 103

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   gearSlotData _myControl;

Example 2:
:   Open any ammobox and click by any gear slots:

    <private> "_display";
    <disableSerialization>;
    <waitUntil> {
    _display [=](a___b) <findDisplay> 106;
    [!](__a) <isNull> _display;
    };
    <uiNamespace> <setVariable> ["/TAG/RscDisplayGear/SlotDataEH", {
    _weaponName [=](a___b) gearSlotData ([_this](Magic_Variables#this) <select> 0);
    _conf [=](a___b) <configFile> [>>](config_greater_greater_name) _confSection [>>](config_greater_greater_name) _weaponName;
    _name [=](a___b) <getText> (_conf [>>](config_greater_greater_name) "displayName");
    _desc [=](a___b) <getText> (_conf [>>](config_greater_greater_name) "Library" [>>](config_greater_greater_name) "libTextDesc");
    _image [=](a___b) <getText> (_conf [>>](config_greater_greater_name) "picture");
    <hint> <parseText> <format> [
    "<t size='1.3' align='center' shadow='true' shadowColor='#000000'>%1</t><br><img image='%2' size='6' align='center' /><br>%3<br>%4",
    _name, _image, _desc
    ];
    }];
    <for> "_i" <from> 107 <to> 145 <do> {
    _display <displayCtrl> _i <ctrlAddEventHandler> ["ButtonClick",
    <format> [
    "_confSection = '%1'; _this call (uiNamespace getVariable '/TAG/RscDisplayGear/SlotDataEH');",
    <if> (_i [>=](a_greater__b) 109 [&&](a____b) _i [<=](a_less__b) 129) <then> { "CfgMagazines" } <else> { "CfgWeapons" }
    ]
    ];
    };

### Additional Information

See also:
:   [gearSlotAmmoCount](gearSlotAmmoCount "gearSlotAmmoCount") [gearIDCAmmoCount](gearIDCAmmoCount "gearIDCAmmoCount")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=gearSlotData&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=gearSlotData&oldid=347667>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")