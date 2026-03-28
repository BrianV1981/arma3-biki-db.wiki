From Bohemia Interactive Community

< [Alef](offline_stub "User:Alef")(Redirected from [alef's Sandbox](index "alef's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

Try [setVehicleInit](setVehicleInit "setVehicleInit") in "killed" EH.  
[addEventHandler](addEventHandler "addEventHandler") "init" on [createVehicle](createVehicle "createVehicle")?  
EH runs a {Code}, that means, sync.
what if run sync {Code} in killed EH?

```
scriptsPath = "scripts\";
startupScript = "";
cameraScript = "";
playerKilledScript = "onPlayerKilled.sqs";
playerRespawnScript = "onPlayerRespawn.sqs";
playerRespawnOtherUnitScript = "onPlayerRespawnOtherUnit.sqs";
playerRespawnSeagullScript = "onPlayerRespawnAsSeagull.sqs";
playerResurrectScript = "onPlayerResurrect.sqs";
teamSwitchScript = "onTeamSwitch.sqs";


class Missions { class Mission0 {
  template=Mission0.Sara;
  param1=1;
  param2=2;
  cadetMode=0;
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=User:Alef/Sandbox&oldid=111752>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")