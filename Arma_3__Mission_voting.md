From Bohemia Interactive Community

(Redirected from [Arma 3: Mission voting](index "Arma 3: Mission voting"))  

Category: [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")

Documentation for server-side voting settings (since Arma 3 1.39 DEV)

## Global voting settings

Global voting settings are used if no voting threshold defined in allowedVoteCmds or/and allowedVotedAdminCmds

```
voteThreshold = <number>;		// Percentage of votes needed to confirm a vote. 
voteMissionPlayers = <number>;	// Start mission-voting when ''X'' numberOfPlayers connect.
```

## Advanced voting settings

### Format

:   **allowedVoteCmds[] = {{***<commandName>*, *<preMissionStart>*, *<postMissionStart>*, *<votingThreshold>***}, ...};**, where:

    * *<commandName>*: [String](String "String") - name of the command, for example "admin"
    * *<preMissionStart>* (Optional): [Boolean](Boolean "Boolean") - [true](true "true") to allow command before mission start. Default: [true](true "true")
    * *<postMissionStart>* (Optional): [Boolean](Boolean "Boolean") - [true](true "true") to allow command after mission start. Default: [true](true "true")
    * *<votingThreshold>* (Optional): [Number](Number "Number") - voting threshold 0...1. Default: value assigned to voteThreshold param. Otherwise 0.5
    * *<percentSideVotingThreshold>* (Optional): [Number](Number "Number") - percent side threshold 0...1. Default: 0.5 (since Arma 3 1.90+ PerformaceBranch)

ⓘ

Not using/specifying *allowedVoteCmds[]* param at all means every voting command is allowed!

### Examples

```
allowedVoteCmds[] = {}; // voting is disabled (not a single command is allowed)
```

```
allowedVoteCmds[] =
{
	{ "admin" },								// will default to {"admin", true, true, 0.5}
	{ "missions",	true,	false, 0.5 },		// not available after mission start
	{ "mission",	true,	true },				// will use global {{hl|voteThreshold}}
	{ "kick",		false,	false, 0.75 },		// not available at all
	{ "restart",	true,	true, -1 },			// invalid threshold value. Will default to global {{hl|voteThreshold}}
	{ "reassign",	false,	true, 0.5 },		// not available before mission start
	{ "kick",		true,	true, 0.55, 0.30 }	// means kicked in case either 55% of all players
												// or 30% of players from his side (west, east, resistance, civilian) voted to kick him
};
```

### allowedVotedAdminCmds

Definition of available commands for voted-in admins (this doesn't affect abilities of normal server admins)
:   allowedVotedAdminCmds[] = { { "CMD1", pre-init, post-init },{ "CMD2", pre-init, post-init }, ... ,{ "CMDn", pre-init, post-init }};

Second and third parameter are optional. If not specified otherwise, they are true by default. (pre-init means prior to mission start, post-init means after a mission started)

Not listing any command ( allowedVotedAdminCmds[] = {}; ) means such commands are disabled for voted-in admin.

Not specifing allowedVotedAdminCmds at all means everything is allowed anytime for voted-in admin!

Commands available for voted admins:

```
allowedVotedAdminCmds[] =
{
	{ "mission",	true, true },
	{ "missions",	true, true },
	{ "restart",	true, true },
	{ "reassign",	true, true },
	{ "kick",		true, true }
};
```

## See Also

* [server config](Arma_3__Server_Config_File "Arma 3: Server Config File")
* [Server Configuration](ArmA__Server_configuration "ArmA: Server configuration")
* [Armed Assault:Dedicated Server](Armed_Assault_Dedicated_Server "Armed Assault:Dedicated Server")
* [ArmA: Server Side Scripting](ArmA__Server_Side_Scripting "ArmA: Server Side Scripting")
* [Operation Flashpoint: Dedicated Server](Operation_Flashpoint__Dedicated_Server "Operation Flashpoint: Dedicated Server")
* [Arma 3: Headless Client](Arma_3__Headless_Client "Arma 3: Headless Client")
* [Arma 3: Server Security](Arma_3__Server_Security "Arma 3: Server Security")
* [Arma: Mission rotation](Arma__Mission_rotation "Arma: Mission rotation")
* [Arma 2 Mission Rotation](Arma_2_Mission_Rotation "Arma 2 Mission Rotation")
* [Arma 2 OA: Multiple Mission Parameters Configuration](Arma_2_OA__Multiple_Mission_Parameters_Configuration "Arma 2 OA: Multiple Mission Parameters Configuration")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Mission_Voting&oldid=365129>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")