From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enables or disables a trait or alters a trait of the given unit. Unit traits consist of unit abilities, which are [Booleans](Boolean "Boolean") and modifiers, which are [Numbers](Number "Number"). Custom trait can only be a [bool](Boolean "Boolean").  
      

    ⓘ

    The command can also be used on vehicles (and drones), and it will get applied to the [effectiveCommander](effectiveCommander "effectiveCommander") of the vehicle. In addition, if the [effectiveCommander](effectiveCommander "effectiveCommander") has a trait, it will get applied to the entire vehicle (for example, the vehicle can become harder to spot due to low **camouflageCoef**)

    Abilities:

    * [Boolean](Boolean "Boolean") **engineer** - Ability to partially repair vehicles with toolkit, equivalent to engineer = 1; in [CfgVehicles](CfgVehicles_Config_Reference "CfgVehicles Config Reference")
    * [Boolean](Boolean "Boolean") **explosiveSpecialist** - Ability to defuse mines with toolkit, equivalent to canDeactivateMines = 1; in CfgVehicles
    * [Boolean](Boolean "Boolean") **medic** - Ability to treat self and others with medikit, equivalent to attendant = 1; in CfgVehicles
    * [Boolean](Boolean "Boolean") **UAVHacker** - Ability to hack enemy and friendly drones, equivalent to uavHacker = 1; in CfgVehicles

    Modifiers:

    * [Number](Number "Number") **audibleCoef** - A lower value means the unit is harder to hear
    * [Number](Number "Number") **camouflageCoef** - A lower value means the unit is harder to spot
    * [Number](Number "Number") **loadCoef** - Equipment weight multiplier affecting fatigue and stamina

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   unit setUnitTrait [skillName, value, isCustom]

Parameters:
:   unit: [Object](Object "Object") - the unit whose trait should be set
:   skillName: [String](String "String") - name of the skill
:   value: [Boolean](Boolean "Boolean") or [Number](Number "Number") - value (see above)
:   isCustom: [Boolean](Boolean "Boolean") - (Optional) Must be set to [true](true "true") in case of custom

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setUnitTrait ["Medic", <true>];

### Additional Information

See also:
:   [getUnitTrait](getUnitTrait "getUnitTrait") [getAllUnitTraits](getAllUnitTraits "getAllUnitTraits")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setUnitTrait&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Apr 27, 2016 - 18:12 (UTC)
:   The higher the value for the loadCoef the less stamina a unit has. Negative values will dramatically increase the stamina actually to a point where it extends the stamina bar.

[Midnight](offline_stub "User:Midnight (page does not exist)") - [c](offline_stub "Special:Contributions/Midnight")
:   Posted on Oct 20, 2017 - 05:49 (UTC)
:   The explosiveSpecialist trait can defuse mines (i.e. satchel charges), whilst the engineer trait alone cannot.

Retrieved from "<https://community.bistudio.com/wiki?title=setUnitTrait&oldid=378120>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")