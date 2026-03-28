From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates a mine of the given type.  
    If the *markers* array only contains one marker name, it is ignored and the *position* parameter is used instead.
    If *markers* contains multiple marker names, one of them is chosen randomly and used as the center of the placement area.  
      
    This command creates objects of the CfgAmmo class named in <configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _type [>>](config_greater_greater_name) "ammo".

    ⓘ

    Unit ability to detect mines depends on many factors:

    The starting value is defined in config, for example ./CfgVehicles/B_soldier_F/detectSkill, which in this case is 12.
    Mine specialist value for example, defined in ./CfgVehicles/B_soldier_exp_F/detectSkill is 38.

    This value is then dynamically reduced depending on factors such as distance, if a unit is in a vehicle, if it is day or night time, how directly unit is looking at the mine, how fast unit is moving, how inconspicuous is the mine or even if it is visible.

Groups:
:   [Mines](offline_stub "Category:Command Group: Mines")

### Syntax

Syntax:
:   createMine [type, position, markers, placement]

Parameters:
:   type: [String](String "String") - mine class name from CfgVehicles
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position")
:   markers: [Array](Array "Array") of [Strings](String "String") - marker name(s)
:   placement: [Number](Number "Number") - placement radius

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   _mine [=](a___b) createMine ["APERSMine", <ASLToAGL> <getPosASL> <player>, [], 3];

Example 2:
:   Create a satchel charge and give the player control over it:

    _charge [=](a___b) createMine ["SatchelCharge_F", <player>, [], 0];
    <player> <addOwnedMine> _charge;

### Additional Information

See also:
:   [allMines](allMines "allMines") [detectedMines](detectedMines "detectedMines") [mineDetectedBy](mineDetectedBy "mineDetectedBy") [mineActive](mineActive "mineActive") [revealMine](revealMine "revealMine") [getAllOwnedMines](getAllOwnedMines "getAllOwnedMines") [addOwnedMine](addOwnedMine "addOwnedMine") [removeOwnedMine](removeOwnedMine "removeOwnedMine") [removeAllOwnedMines](removeAllOwnedMines "removeAllOwnedMines")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createMine&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Jun 05, 2017 - 22:43 (UTC)
:   Note that this command uses AGL (very similar to ASL) positions, so if you want to use the moored or seabed mine, you'll have to find the appropriate negative z value that is underwater and convert that to ASL.
    Also note that you can't adjust the positions of sea mines after they've been created. The command is either ignored or not propagated across the network to clients.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 25, 2019 - 03:28 (UTC)
:   The following explosives used in Arma 3 can be created with this command:

    | Mines | Remote detonation charges |
    | --- | --- |
    | * "ATMine" * "APERSMine" * "APERSBoundingMine" * "SLAMDirectionalMine" * "APERSTripMine" * "UnderwaterMine" * "UnderwaterMineAB" * "UnderwaterMinePDM" | * "SatchelCharge_F" * "DemoCharge_F" * "Claymore_F" * "IEDUrbanBig_F" * "IEDLandBig_F" * "IEDUrbanSmall_F" * "IEDLandSmall_F" |

Retrieved from "<https://community.bistudio.com/wiki?title=createMine&oldid=377391>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mines](offline_stub "Category:Command Group: Mines")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")