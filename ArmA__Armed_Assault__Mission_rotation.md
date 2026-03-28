From Bohemia Interactive Community

(Redirected from [ArmA: Armed Assault: Mission rotation](index "ArmA: Armed Assault: Mission rotation"))  

Categories: [Operation Flashpoint: Multiplayer](offline_stub "Category:Operation Flashpoint: Multiplayer")[ArmA: Armed Assault: Multiplayer](offline_stub "Category:ArmA: Armed Assault: Multiplayer")

[![Armed Assault](/wikidata/images/thumb/e/ef/Logo_A1_black.png/48px-Logo_A1_black.png)](offline_stub "Armed Assault")

This article is about Armed Assault. For Arma 3, see [Arma 3: Server Config File - Mission Rotation](Arma_3__Server_Config_File#Mission_Rotation "Arma 3: Server Config File").

The following example shows one for the missions included with the ArmA demo.

```
class Missions
{
	class MPCTF_01 // name for the mission, can be anything
	{
		template = M02CaptureTheFlag.SaraLite; // omit the .pbo suffix
		cadetMode = 1; // difficulty 0=veteran 1=cadet
	};
	class MPCOOP_01
	{
		template = M01Cooperative.SaraLite;
		cadetMode = 1;
	};
	class MPCTI_01
	{
		template = M03ConquerTheIsland.SaraLite;
		cadetMode = 1;
	};
};
```

## See Also

* [server config](Arma_3__Server_Config_File "Arma 3: Server Config File")
* [Operation Flashpoint: Dedicated Server](Operation_Flashpoint__Dedicated_Server "Operation Flashpoint: Dedicated Server")
* [Server Configuration](ArmA__Server_configuration "ArmA: Server configuration")
* [Armed Assault:Dedicated Server](Armed_Assault_Dedicated_Server "Armed Assault:Dedicated Server")
* [ArmA: Server Side Scripting](ArmA__Server_Side_Scripting "ArmA: Server Side Scripting")
* [Arma 2: Mission Rotation](Arma_2__Mission_Rotation "Arma 2: Mission Rotation")
* [Arma 2 OA: Multiple Mission Parameters Configuration](Arma_2_OA__Multiple_Mission_Parameters_Configuration "Arma 2 OA: Multiple Mission Parameters Configuration")
* [Arma 3: Headless Client](Arma_3__Headless_Client "Arma 3: Headless Client")
* [Arma 3: Server Security](Arma_3__Server_Security "Arma 3: Server Security")
* [Arma 3: Mission Voting](Arma_3__Mission_Voting "Arma 3: Mission Voting")
* [Arma 3: Server Config File - Mission Rotation](Arma_3__Server_Config_File#Mission_Rotation "Arma 3: Server Config File")

Retrieved from "<https://community.bistudio.com/wiki?title=ArmA:_Armed_Assault:_Mission_Rotation&oldid=365132>"

[Categories](offline_stub "Special:Categories"):

* [Operation Flashpoint: Multiplayer](offline_stub "Category:Operation Flashpoint: Multiplayer")
* [ArmA: Armed Assault: Multiplayer](offline_stub "Category:ArmA: Armed Assault: Multiplayer")