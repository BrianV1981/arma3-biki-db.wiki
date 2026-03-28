From Bohemia Interactive Community

(Redirected from [Heliport](index "Heliport"))  

Category: [Take On Helicopters: Editor Modules](offline_stub "Category:Take On Helicopters: Editor Modules")

Heliport Module creates heliport composition as seen in [Take On Helicopters](Take_On_Helicopters "Take On Helicopters") campaign, including helicopters player purchased and all their components and damage status.

## Mission Usage

### Startup

1. Place *Modules (F7) > Heliport* logic
2. Place empty helicopter which will be used as a default helicopter
3. Synchronize (F5) the helicopter with the module logic

### Optional logic variables

* **hsim_helicopterDefault = [Object](Object "Object") or [String](String "String");** - Sets default helicopter withoit need to synchronize it. When String is used, it contains vehicle class of helicopter which will be created.

:   :   Example: *this setvariable ["hsim_helicopterDefault","Heli_Medium01_H"];*
    :   Default value: None

* **allowAmbientLife = [Boolean](Boolean "Boolean");** - True to enable ambient [planes](Ambient_Planes "Ambient Planes"), [boats](Ambient_Boats "Ambient Boats") and [helicopters](Ambient_Helicopters "Ambient Helicopters").

:   :   Example: *this setvariable ["allowAmbientLife",false];*
    :   Default value: true

* **allowSetDate = [Boolean](Boolean "Boolean");** - True to enable changing date according to heliport progress (every finished mission adds one day to the progress).

:   :   Example: *this setvariable ["allowSetDate",false];*
    :   Default value: true

### Optional global variables

Presence of following variable can affect how Heliport init behaves:

* **hsim_heli = [Object](Object "Object");** - Forced helicopter, will replace helicopter selected by player on heliport.
  + If engine is not running (e.g. not set as Flying in editor), it is teleported on heliport's helipad.
  + If player is not in any vehicle, he's teleported in fron of the helicopter

* **hsim_heliForced = [Object](Object "Object");** - Forced helicopter, ignores any teleporting to heliport.

## Addon Usage

*Main article: [CfgBase](CfgBase "CfgBase")*

You can add new helicopters or items, add a heliport compositions or new staff members.

Retrieved from "<https://community.bistudio.com/wiki?title=Take_On_Helicopters:_Heliport_Module&oldid=179502>"

[Category](offline_stub "Special:Categories"):

* [Take On Helicopters: Editor Modules](offline_stub "Category:Take On Helicopters: Editor Modules")