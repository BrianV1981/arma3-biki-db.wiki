From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Gets unit faction. Factions were introduced in Arma 2 and are defined under *CfgFactionClasses*.

    | Side | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") |
    | --- | --- | --- | --- |
    | [west](west "west")/[blufor](blufor "blufor") | * USMC * CDF | * BIS_US * BIS_CZ * BIS_GER * BIS_BAF (BAF DLC) | * BLU_F (NATO) * BLU_G_F (FIA) * BLU_T_F (Pacific NATO, Apex Expansion) * BLU_CTRG_F (Pacific CTRG, Apex Expansion) * BLU_GEN_F (Gendarmerie, Apex Expansion) * BLU_W_F (Woodland NATO, Contact Expansion) |
    | [east](east "east")/[opfor](opfor "opfor") | * INS (ChDKZ) * RU (Russia) | * BIS_TK (Takistan army) * BIS_TK_INS (TK insurgents) | * OPF_F (Iranian CSAT) * OPF_G_F (FIA) * OPF_T_F (Chinese CSAT, Apex Expansion) * OPF_R_F (Spetznatz, Contact Expansion) |
    | [resistance](resistance "resistance")/ [independent](independent "independent") | * GUE (Guerilla) | * BIS_TK_GUE * BIS_UN (United Nations) * PMC_BAF (PMC DLC) | * IND_F (AAF) * IND_G_F (FIA) * IND_C_F (Syndikat, Apex Expansion) * IND_E_F (LDF, Contact Expansion) * IND_L_F (Looters, Contact Expansion) |
    | [civilian](civilian "civilian") | * CIV * CIV_RU | * BIS_TK_CIV * BIS_CIV_special | * CIV_F * CIV_IDAP_F (Laws of War DLC) |

    ⓘ

    If a unit's faction is not defined in its config, an empty string is returned.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Sides](offline_stub "Category:Command Group: Sides")

### Syntax

Syntax:
:   faction unitName

Parameters:
:   unitName: [Object](Object "Object")

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   <private> _playerFaction [=](a___b) faction <player>;

### Additional Information

See also:
:   [side](side "side") [Side](Side "Side")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=faction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Mar 19, 2010 - 16:56 (UTC)
:   Faction behaves slightly differently to [side](side "side"). Side can refer to the pilot or commander of a vehicle, but faction never changes. It always returns the 'country of manufacture'.

Retrieved from "<https://community.bistudio.com/wiki?title=faction&oldid=370764>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")