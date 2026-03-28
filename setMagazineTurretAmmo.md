From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   Sets ammo count to given amount for given turret magazine.

    ⓘ

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") The magazine is first checked if it is loaded into the turret weapon, if not, the command falls back to old behaviour of selecting the first magazine from the list of available magazines.
    In most cases it will be the loaded magazine.

    ⚠

    The turret itself **must** be local (see [turretLocal](turretLocal "turretLocal"), [turretOwner](turretOwner "turretOwner")).

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   vehicle setMagazineTurretAmmo [magazineClass, ammoCount, turretPath]

Parameters:
:   vehicle: [Object](Object "Object")
:   magazineClass: [String](String "String")
:   ammoCount: [Number](Number "Number")
:   turretPath: [Turret Path](Turret_Path "Turret Path") - [-1] for driver turret is supported

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myMRAP setMagazineTurretAmmo ["200Rnd_127x99_mag_Tracer_Red", 30, [0]];

Example 2:
:   Set ammo count on commander turret from server:

    _tank [=](a___b) tank;
    _turret [=](a___b) [0,0];
    _magazine [=](a___b) "200Rnd_127x99_mag_Tracer_Red";
    _ammo [=](a___b) 10;
    [_tank, [_magazine, _ammo, _turret]] <remoteExec> ["setMagazineTurretAmmo", _tank <turretOwner> _turret];

### Additional Information

See also:
:   [magazineTurretAmmo](magazineTurretAmmo "magazineTurretAmmo") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [turretLocal](turretLocal "turretLocal") [turretOwner](turretOwner "turretOwner")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMagazineTurretAmmo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMagazineTurretAmmo&oldid=377488>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")