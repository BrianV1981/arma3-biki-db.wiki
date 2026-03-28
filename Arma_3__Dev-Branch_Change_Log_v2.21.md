From Bohemia Interactive Community

Category: [Arma 3: Dev-Branch Change Logs](offline_stub "Category:Arma 3: Dev-Branch Change Logs")

# 04-03-2026

*EXE rev. 153584 (game)*  
*EXE rev. 153584 (Launcher)*  
*Size: ~83 MB*

**ENGINE**

* Fixed: [diag_exportTerrainSVG](diag_exportTerrainSVG "diag exportTerrainSVG") was not escaping "&" in town names, and removed a superfluous semicolon in the style
* Fixed: Red-tinted image when enabling a blur Post Processing effect in Thermal Imaging
* Added: A property to [getVideoOptions](getVideoOptions "getVideoOptions") to detect Reshade, DXVK, and other rendering modifications
* Tweaked: Adjustments to prone weapon deployment to prevent the player floating or sinking into the ground
* Added: *windDir* / *windSpeed* animation sources for entities (behavior still being iterated)

**LAUNCHER**

* Fixed: Slow profile scanning on Proton

Missed in prior logs:

* Added: It is now possible to edit mods while the game is running, and to start multiple game instances
* Removed: Option to start 32-bit version of the game (and related features, but binaries are still distributed for now)
* Added: Option to launch Server / Profiling / Diagnostic executables
* Added: Icon in the mod list to indicate mods that contain [Extensions](Extensions "Extensions")

# 11-02-2026

*EXE rev. 153537 (game)*  
*EXE rev. 153540 (Launcher)*  
*Size: ~270 MB*

**DATA**

* Fixed: The network map in Contact's "Carpe Noctem" was not loading from saves
* Fixed: Typo in the SUV list of available textures (the grey texture should now be available in Eden Editor and Virtual Garage)
* Tweaked: Dev / Prof / RC change logs were re-directed to [Community Wiki](https://community.bistudio.com/wiki/Category:Arma_3:_Change_Logs)

**ENGINE**

* Tweaked: [getShotInfo](getShotInfo "getShotInfo") is expanded with shot owner and shot instigator return values
* Added: Alternative syntax to the [triggerAmmo](triggerAmmo "triggerAmmo") script command with the ability to set trigger time and trigger distance - [FT-T184143](https://feedback.bistudio.com/T184143)
* Fixed: Units in combat were reporting smoke throws when chemlights were thrown
* Tweaked: [compatibleMagazines](compatibleMagazines "compatibleMagazines") can now also take an ammo name - [FT-T196535](https://feedback.bistudio.com/T196535)
* Fixed: Possible crash in *compatibleXXX* script commands when an invalid class name is given
* Fixed: Weather configuration would not be reloaded on terrain changes
* Fixed: RPT Logging could get disabled when opening the mission loading dialog in Eden Editor - [FT-T196576](https://feedback.bistudio.com/T196576)
* Fixed: Player not being able to issue 'return to formation' commands while having a pending command
* Fixed: [createHashMapObject](createHashMapObject "createHashMapObject") did not accept string in its "#type" parameter - [FT-T196636](https://feedback.bistudio.com/T196636)
* Fixed: Call on a [HashMap](HashMap "HashMap") object with an unscheduled "#flag" would loose callstack information - [FT-T196813](https://feedback.bistudio.com/T196813)
* Tweaked: RPT Mod / DLC lists are now left-aligned - [FT-T196884](https://feedback.bistudio.com/T196884)
* Fixed: UAVs could not be used by a respawned player - [FT-T196936](https://feedback.bistudio.com/T196936)
* Added: Support for suppression by hand grenades including Event Handler triggering
* Added: 2 new config parameters for hand grenades: *suppressionRadiusGrenadeClose* (default 5) and *dangerRadiusGrenadeClose* (default 3)
* Tweaked: AI units will now shout a warning if an enemy hand grenade is detected nearby before taking defensive actions - [FT-T180926](https://feedback.bistudio.com/T180926)
* Tweaked: A few changes to custom radio addition handling to prevent a possible crash
* Tweaked: Added multiplayer compatible alternative syntax to [UAVControl](UAVControl "UAVControl")
* Fixed: [nearEntities](nearEntities "nearEntities") ignored the area parameter when any type was requested - [FT-T197081](https://feedback.bistudio.com/T197081)
* Fixed: Passing a non-existent type to [nearEntities](nearEntities "nearEntities") was returning entities of any type instead of none - [FT-T197081](https://feedback.bistudio.com/T197081)
* Tweaked: Area and marker parameters for [nearEntities](nearEntities "nearEntities") were updated to match with [inArea](inArea "inArea") parameters - [FT-T197081](https://feedback.bistudio.com/T197081)

# 17-12-2025

*EXE rev. 153496 (game)*  
*EXE rev. 153496 (Launcher)*  
*Size: ~81 MB*

**ENGINE**

* Fixed: Possible crash when loading an old campaign save
* Fixed: Possible crash when using [setVehicleAmmoDef](setVehicleAmmoDef "setVehicleAmmoDef") script command
* Fixed: [attachTo](attachTo "attachTo") with *followBoneRotation* would not apply hand IK and head mimic animations - [FT-T189084](https://feedback.bistudio.com/T189084)
* Fixed: *bisign* and *bikey* files would not be loaded on Linux
* Changed: Remote controlled UAV pilots can now control lights and collision lights - [FT-T196161](https://feedback.bistudio.com/T196161)
* Added: Vehicle exhaust particle emitter positions can now be animated - [FT-T196146](https://feedback.bistudio.com/T196146)
* Fixed: [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") would not correctly handle input from non-ASCII keyboard layouts - [FT-T196167](https://feedback.bistudio.com/T196167)
* Added: [compatibleWeapons](compatibleWeapons "compatibleWeapons") script command
* Tweaked: [compatibleItems](compatibleItems "compatibleItems") and [compatibleMagazines](compatibleMagazines "compatibleMagazines") now support case-insensitive entries for muzzles and weapon slots
* Tweaked: [canAdd](canAdd "canAdd") is now also case-insensitive to muzzle and weapon slot entries
* Fixed: Airplane engine state would flicker and spam Event Handler when using analogue throttle with a broken engine
* Fixed: Unit reporting for thrown grenade ("Frag out!") was not triggering for hand grenades - [FT-T180926](https://feedback.bistudio.com/T180926)
* Added: *"ScriptSpawned"* mission Event Handler - [FT-T171265](https://feedback.bistudio.com/T171265)
* Added: Script handles can now be used in [hashValue](hashValue "hashValue"), additionally [diag_activeSQFScripts](diag_activeSQFScripts "diag activeSQFScripts") now also includes the hashed handle of running scripts
* Added: [pylonAction](pylonAction "pylonAction") script command
* Fixed: The pylon transformation's orientation in [getAllPylonsInfo](getAllPylonsInfo "getAllPylonsInfo") was reversed

# 03-12-2025

*EXE rev. 153454 (game)*  
*EXE rev. 153454 (Launcher)*  
*Size: ~108 MB*

**DATA**

* Fixed: LDF Sweater uniform was showing the wrong ground texture
* Tweaked: Moved Chemical Detector, Decon Kit, Antidote Kit and LDF UAV controller models to Weapons_F, so they no longer trigger DLC branding
* Tweaked: The walkable surface on USS Freedom ship - [FT-T124858](https://feedback.bistudio.com/T124858), [FT-T124759](https://feedback.bistudio.com/T124759), [FT-T124494](https://feedback.bistudio.com/T124494)
* Fixed: A hole in the fire geometry of the Ghost Hawk - [FT-T195756](https://feedback.bistudio.com/T195756)
* Fixed: Ghost Hawk wheels not rotating correctly when AFM is enabled
* Added: [BIS_fnc_channelNumToRadioChannelID](BIS_fnc_channelNumToRadioChannelID "BIS fnc channelNumToRadioChannelID") and [BIS_fnc_radioChannelIDToChannelNum](BIS_fnc_radioChannelIDToChannelNum "BIS fnc radioChannelIDToChannelNum") functions
* Fixed: [BIS_fnc_kbTellLocal](BIS_fnc_kbTellLocal "BIS fnc kbTellLocal") was not checking mission or campaign configs - [FT-T127729](https://feedback.bistudio.com/T127729)
* Tweaked: Radio item detection now includes checking for any item in the radio inventory slot - [FT-T127729](https://feedback.bistudio.com/T127729)
* Fixed: Karts DLC helmets were not properly marked as content from DLC in Arsenal
* Changed: Debug text font (script error messages) to one that supports non-ASCII characters
* Tweaked: PCML damage config so AI is able to engage tanks with this weapon (e.g. T-100)

**ENGINE**

* Tweaked: Further custom chat code refactoring and optimization to accommodate a large number of custom channels - [FT-T194246](https://feedback.bistudio.com/T194246), [FT-T159403](https://feedback.bistudio.com/T159403), [FT-T85311](https://feedback.bistudio.com/T85311)
* Added: 40 custom radio channels to the existing 10 - [FT-T194246](https://feedback.bistudio.com/T194246), [FT-T159403](https://feedback.bistudio.com/T159403), [FT-T85311](https://feedback.bistudio.com/T85311)
* Tweaked: Added alternate syntax to [radioChannelInfo](radioChannelInfo "radioChannelInfo") script command - [FT-T194246](https://feedback.bistudio.com/T194246), [FT-T159403](https://feedback.bistudio.com/T159403), [FT-T85311](https://feedback.bistudio.com/T85311)
* Fixed: Potential VoN indicator not displaying due to a clash with other speaking players
* Added: SuperExt shader now uses emissive property alpha channel as a multiplier of the emissive texture - [FT-T196021](https://feedback.bistudio.com/T196021)
* Tweaked: Added loop option to [playSound3D](playSound3D "playSound3D") and [playSoundUI](playSoundUI "playSoundUI") - [FT-T195793](https://feedback.bistudio.com/T195793)
* Tweaked: [soundParams](soundParams "soundParams") extended to return looped status - [FT-T195793](https://feedback.bistudio.com/T195793)
* Tweaked: [soundParams](soundParams "soundParams") can now return all IDs of the currently playing sound - [FT-T195793](https://feedback.bistudio.com/T195793)
* Added: [getEventHandlerInfo](getEventHandlerInfo "getEventHandlerInfo") now also supports Eden Editor events
* Added: Ability to set VoN callsign on custom radio channel - [FT-T175722](https://feedback.bistudio.com/T175722)
* Fixed: [curatorEditableObjects](curatorEditableObjects "curatorEditableObjects") could accumulate null objects without the ability to remove them
* Fixed: Possible crash in [selectionPosition](selectionPosition "selectionPosition") command if the shape geometry is not loaded yet
* Added: "StaminaDrainCoef" to [setUnitTrait](setUnitTrait "setUnitTrait") to influence stamina drain rate - [FT-T192934](https://feedback.bistudio.com/T192934)
* Added: *aiAwareIsCautious* config property for tanks (setting this to 0 will make them work like cars that do not consider aware mode) - [FT-T191476](https://feedback.bistudio.com/T191476)
* Added: *collisionSoundOverride*/*collisionDamageCoef* config properties for building types
* Fixed: Crash when spawning an animal with [create3DENEntity](create3DENEntity "create3DENEntity")

# 19-11-2025

*EXE rev. 153422 (game)*  
*EXE rev. 153423 (Launcher)*  
*Size: ~84 MB*

**DATA**

* Fixed: Various data pipeline errors introduced in the previous version

**ENGINE**

* Fixed: Wrong default value text in [radioChannelSetLabel](radioChannelSetLabel "radioChannelSetLabel")
* Fixed: [setCurrentChannel](setCurrentChannel "setCurrentChannel") was not selecting the last custom channel - [FT-T85311](https://feedback.bistudio.com/T85311)
* Added: Additional ten channels to Custom Radio - [FT-T194246](https://feedback.bistudio.com/T194246), [FT-T159403](https://feedback.bistudio.com/T159403), [FT-T85311](https://feedback.bistudio.com/T85311)
* Fixed: Config Viewer showed the wrong parents array
* Changed: Missing model files are now replaced by a default placeholder model to prevent crashes when a model is missing
* Added: Ability to use custom texture for arrows to [drawIcon3D](drawIcon3D "drawIcon3D") - [FT-T181489](https://feedback.bistudio.com/T181489)
* Fixed: *@arrowText* size had no effect - [FT-T181489](https://feedback.bistudio.com/T181489)
* Fixed: Passing an invalid channel to [radioChannelInfo](radioChannelInfo "radioChannelInfo") was returning an empty array - [FT-T194246](https://feedback.bistudio.com/T194246), [FT-T159403](https://feedback.bistudio.com/T159403), [FT-T85311](https://feedback.bistudio.com/T85311)

# 12-11-2025

*EXE rev. 153405 (game)*  
*EXE rev. 153405 (Launcher)*  
*Size: ~96 MB*

**DATA**

* Fixed: SAM systems were emitting sound even after destruction - [FT-T130979](https://feedback.bistudio.com/T130979)
* Tweaked: [BIS_fnc_returnParents](BIS_fnc_returnParents "BIS fnc returnParents") is optimized for performance
* Tweaked: [BIS_fnc_returnChildren](BIS_fnc_returnChildren "BIS fnc returnChildren") is optimized for performance - [FT-T83458](https://feedback.bistudio.com/T83458)
* Added: More [addAction](addAction "addAction") parameters for [BIS_fnc_holdActionAdd](BIS_fnc_holdActionAdd "BIS fnc holdActionAdd") - [FT-T179964](https://feedback.bistudio.com/T179964)
* Fixed: [BIS_fnc_gridToPos](BIS_fnc_gridToPos "BIS fnc gridToPos") was not working in Eden Editor
* Fixed: [format](format "format") script error in Escape from Stratis scenario
* Fixed: "Updating base class" warnings in base game data
* Fixed: [groupID](groupID "groupID") was not broadcast in Group Callsign module - [FT-T117142](https://feedback.bistudio.com/T117142)
* Fixed: Default texture error on the flagpole (PortableFlagPole_01_F) - [FT-T195033](https://feedback.bistudio.com/T195033)
* Fixed: Ammo variant of HEMTT was missing chimney in first resolution LOD - [FT-T126715](https://feedback.bistudio.com/T126715)
* Fixed: Missing close X button in the loadout menu - [FT-T176681](https://feedback.bistudio.com/T176681)

**ENGINE**

* Fixed: Temporary freeze and improved performance when opening Eden Editor "Load Mission" dialog
* Added: "ts3server:" as allowed protocol for openable URLs (button/links) - [FT-T195169](https://feedback.bistudio.com/T195169)
* Added: Alternative syntax to the drawIcon3D script command with extended capabilities - [FT-T194108](https://feedback.bistudio.com/T194108), [FT-T169233](https://feedback.bistudio.com/T169233), [FT-T167397](https://feedback.bistudio.com/T167397)
* Added: Alternative syntax to the [getTextureInfo](getTextureInfo "getTextureInfo") script command to return texture screen width
* Added: Option to set group icon offset for 3D drawing separately - [FT-T170299](https://feedback.bistudio.com/T170299)
* Tweaked: [drawIcon3D](drawIcon3D "drawIcon3D") was still added to the draw queue when the game was paused - [FT-T167397](https://feedback.bistudio.com/T167397)
* Added: Progress bar feature to the [drawIcon3D](drawIcon3D "drawIcon3D")
* Tweaked: [getTextWidth](getTextWidth "getTextWidth") can now use current font and size by default
* Fixed: Ampersand character in item description name was breaking tooltips in inventory - [FT-T195596](https://feedback.bistudio.com/T195596)
* Added: Engine support for custom marker color in Eden Editor (data WIP) - [FT-T186076](https://feedback.bistudio.com/T186076)
* Added: [getLightInfo](getLightInfo "getLightInfo") script command - [FT-T188531](https://feedback.bistudio.com/T188531)
* Fixed: [compatibleMagazines](compatibleMagazines "compatibleMagazines") would return duplicate magazines when given muzzle parameter - [FT-T195724](https://feedback.bistudio.com/T195724)

# 22-10-2025

*EXE rev. 153361 (game)*  
*EXE rev. 153361 (Launcher)*  
*Size: ~82 MB*

**ENGINE**

* Fixed: "Ref to nonnetwork object" if a vehicle Init script tries to send any network message relating to the vehicle
* Fixed: Rendering could get stuck for a few seconds when right-clicking the spectrum device in thermal vision
* Fixed: [setShotParents](setShotParents "setShotParents") would not assign the *Instigator* if it's Owner was [objNull](objNull "objNull")
* Fixed: Very long loading times for some mod-packs
* Added: Optional parameter to [setParticleCircle](setParticleCircle "setParticleCircle") to ignore surfaces - [FT-T162981](https://feedback.bistudio.com/T162981)
* Fixed: Config array += did not support appending array values - [FT-T195196](https://feedback.bistudio.com/T195196)
* Changed: More detailed source information in "Updating base class" warnings
* Fixed: "Updating base class" warnings would show the wrong config as "original" if the class had no members
* Changed: Silenced "Updating base class" warnings if the base was a forward declaration (except if -debug is set because it still indicates a load order issue)
* Added: Config class can now contain "delete" and definition of class with same name (to delete&recreate classes for intentional base class change)
* Fixed: Crash caused by malformed script
* Added: Alternative syntax to [configHierarchy](configHierarchy "configHierarchy") script command - [FT-T83667](https://feedback.bistudio.com/T83667)
* Added: Alternative syntax to [configClasses](configClasses "configClasses") script command - [FT-T83667](https://feedback.bistudio.com/T83667)
* Fixed: Structured text hint color would persist through mission restart and get applied on all hints
* Added: Alternative syntax to [needReload](needReload "needReload") script command - [FT-T151761](https://feedback.bistudio.com/T151761)
* Fixed: Player or AI unit on passenger seat would report "No Fuel" radio message even though they don't know the fuel status from that seat
* Fixed: Game failed to extract key out of *bisign* for EBO files if the *bikey* is missing from the keys folder (leading to signature check failures)
* Added: *-noWindowBorder* command line parameter to start game in borderless window
* Changed: The "Copy Version" hotkey now also works in camera sequences and multiplayer
* Fixed: [selectLeader](selectLeader "selectLeader") could select a leader who is in a different group - this could lead to game crash, now the command does an implicit 'join' into the group
* Fixed: Some [Group Event Handlers](Arma_3__Event_Handlers#Group_Event_Handlers "Arma 3: Event Handlers") could cause game crash if the Event Handler code would re-trigger the event
* Added: [disableAI](disableAI "disableAI") command to block all AI leader commanding
* Fixed: [lockCameraTo](lockCameraTo "lockCameraTo") with temporary flag could get stuck if the target is beyond turret limits
* Added: Option for soft-set of turret limits to the [setTurretLimits](setTurretLimits "setTurretLimits") script command - [FT-T170696](https://feedback.bistudio.com/T170696)

# 08-10-2025

*EXE rev. 153321 (game)*  
*EXE rev. 153321 (Launcher)*  
*Size: ~203 MB*

**DATA**

* Fixed: Empty VO sample in Showcase Fighter Jets
* Fixed: Firing Drill steel plate targets would not react to hits properly after restarting a drill

**ENGINE**

* Reverted: The [setDamage](setDamage "setDamage") reviving change
* Added: Command-line parameter *-profileGameStart*, which will profile the game start and write results to a file ([Diagnostics binary](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") only)
* Tweaked: Improved game startup speed with more multithreading
* Fixed: [HashMap](HashMap "HashMap") *compileFinal* did not keep HashMapObject's *NoCopy* flag - <https://feedback.bistudio.com/T194855>
* Fixed: [HashMap](HashMap "HashMap") non-existent values would get replaced by nil values when stored into [profileNamespace](profileNamespace "profileNamespace")
* Fixed: [setMarkerShadow](setMarkerShadow "setMarkerShadow") did not sync in multiplayer - <https://feedback.bistudio.com/T194883>
* Fixed: Game would not load mods from a read-only mod folder - <https://feedback.bistudio.com/T121694>
* Changed: "Cannot find base class" config error is now a warning, and will try to load anyway without inheriting base class
* Added: CfgPatches *skipWhenAnyAddonPresent* property - <https://feedback.bistudio.com/T195122>
* Changed: Client now does not send files larger than a server's *maxCustomFileSize* limit (preventing server from kicking the client) - <https://feedback.bistudio.com/T193138>
* Added: Automatic cleaning of the MPMissionsCache folder (if above 1GB, deleting the oldest files that are over 50MB, except for the 5 newest) - <https://feedback.bistudio.com/T195101>
* Added: Scripted Post Processing effects are now visible in Thermal Imaging view
* Fixed: Saving the game while on the map screen would show a gray background on the saving display
* Added: [server.cfg](Arma_3__Server_Config_File "Arma 3: Server Config File")/*AdvancedOptions*/*logPlayerConnectionStates* to log player "connecting" progress

# 24-09-2025

*EXE rev. 153280 (game)*  
*EXE rev. 153280 (Launcher)*  
*Size: ~84 MB*

**DATA**

* Fixed: USS Freedom rotation causing disconnected parts (thanks *Markoo*) - <https://feedback.bistudio.com/T124858>
* Tweaked: Quadbike KIA crew now remains in KIA pose in the vehicle

**ENGINE**

* Changed: Increased number of RenderTarget's from 8 to 10
* Tweaked: Improved game startup time if improperly created mods log many error messages
* Fixed: Destroying streetlights (any House simulation object with attached lights) while simulation is disabled would leave behind floating light emitters
* Fixed: Going back from slot selection in a multiplayer campaign would start the next mission instead of showing mission selection
* Fixed: Mines with a wire trigger did not update their trigger location when teleported or moved - <https://feedback.bistudio.com/T193669>
* Added: Server-side log warning when headless client slot has no assigned name which makes it unusable
* Fixed: Several "Ref to nonnetwork object" occurences - <https://feedback.bistudio.com/T178229>, <https://feedback.bistudio.com/T171682>
* Fixed: [setDamage](setDamage "setDamage") 0 would not properly reset the 'alive' state of most Entities (this will get reverted in favor of a setDamage alias with opt-in behavior)

# 17-09-2025

*EXE rev. 153240 (game)*  
*EXE rev. 153243 (Launcher)*  
*Size: ~87 MB*

**DATA**

* Fixed: Spectrum Device scripts could switch the camera back to the player when using ADS and switching to it on a remote-controlled character (thanks *Rook*)
* Fixed: It was possible to get stuck in Showcase Laws of War's "Non-Combatants" simulation when respawning after clearing a room
* Tweaked: Restored some darkness to Showcase Zeus as intended by its creator
* Added: Syntax highlight template for the Notepad++ export to [script command utility](Arma_3__Utilities#Script_Commands "Arma 3: Utilities")

**ENGINE**

* Fixed: [createSoundSource](createSoundSource "createSoundSource") ignored speed of sound - <https://feedback.bistudio.com/T177285>
* Fixed: [throwables](throwables "throwables") script command return was inconsistent
* Tweaked: Added optional parameter to throwables to return empty magazines
* Tweaked: [throwables](throwables "throwables") and [currentThrowable](currentThrowable "currentThrowable") format now includes ammo count
* Added: Support for *keepInInventory* config parameter and throw muzzles
* Added: [removeWeaponItem](removeWeaponItem "removeWeaponItem") script command
* Fixed: Mismatch of shot dispersion in multiplayer - <https://feedback.bistudio.com/T194410>
* Tweaked: Amphibious tank steering in water - <https://feedback.bistudio.com/T170421>
* Fixed: ["Take"](Arma_3__Event_Handlers#Take "Arma 3: Event Handlers") Entity Event Handler did not fire when using the "Rearm" action - <https://feedback.bistudio.com/T194245>
* Fixed: Creating a [CYCLE waypoint](Waypoints "Waypoints") sometimes crashed the game
* Fixed: [nearSupplies](nearSupplies "nearSupplies") alternate syntax did not work - <https://feedback.bistudio.com/T194780>
* Fixed: [calculatePath](calculatePath "calculatePath") did not work when the starting position was too far out of terrain bounds - <https://feedback.bistudio.com/T193491>
* Fixed: Aircraft autopilot would reduce speed to the wrong value and change vectoring mode in VTOL when input focus is lost - <https://feedback.bistudio.com/T192405>
* Fixed: Aircraft autopilot would not be able to catch an airplane on too steep a dive when input focus is lost - <https://feedback.bistudio.com/T192405>

# 27-08-2025

*EXE rev. 153171 (game)*  
*EXE rev. 153171 (Launcher)*  
*Size: ~87 MB*

**DATA**

* Added: New options in Audio Options UI for input device selection
* Fixed: Script errors in "Anomalous Phenomena" - <https://feedback.bistudio.com/T186146>

**ENGINE**

* Added: "extension" [Texture source](Procedural_Textures "Procedural Textures")
* Fixed: Empty subgroups would not be removed from groups and could trigger errors

**LAUNCHER**

* Fixed: Custom command line parameters in launcher could inadvertently be filled with undesired parameters

# 13-08-2025

*EXE rev. 153122 (game)*  
*EXE rev. 153122 (Launcher)*  
*Size: ~101 MB*

**DATA**

* Fixed: Collateral damage detection in "Altis Requiem" made fairer to player - <https://feedback.bistudio.com/T170768>
* Fixed: Several script errors on starting "Old Man"
* Fixed: Script error in CoF: Green when running around the CoF before starting proper - <https://feedback.bistudio.com/T175788>

**ENGINE**

* Tweaked: Optimization for loading of Car/Tank vehicles, which speeds up Eden Editor mission loading and reduces lag spikes when spawning vehicles
* Changed: Replaced special internal allocator with main allocator, which works more efficiently with file cache and script values
* Added: "VoNStateChanged" entity [Event Handler](Arma_3__Event_Handlers "Arma 3: Event Handlers") - <https://feedback.bistudio.com/T193790>
* Fixed: Stereo audio in Proton (thanks *Madbug*)
* Added: Interior sound controller for explosions - <https://feedback.bistudio.com/T193903>

# 06-08-2025

*EXE rev. 153122 (game)*  
*EXE rev. 153122 (Launcher)*  
*Size: ~2.9 GB*

**DATA**

* Tweaked: All addons were repacked using new pipelines (this is not expected to change anything for players, but please report any new errors like missing data)
* Tweaked: View geometries of a couple of Livonia and Tanoa buildings - [FT-T146447](https://feedback.bistudio.com/T146447)
* Tweaked: Collision model of Livonia's Small Church - [FT-T149484](https://feedback.bistudio.com/T149484)
* Tweaked: Adjusted Fire Geometry on the Garage Office structure - [FT-T149647](https://feedback.bistudio.com/T149647)
* Fixed: Damaged Greenhouse door sound - [FT-T151290](https://feedback.bistudio.com/T151290)
* Added: Eden Editor attribute for radar dish rotation to Mobile Radar
* Fixed: Physics layer geometry of Barracks (Large), which was not being updated correctly when doors were manipulated - [FT-T161544](https://feedback.bistudio.com/T161544)
* Fixed: Incorrect value for *numberOfDoors* in the *Land_House_1B01_F* config file - [FT-T163053](https://feedback.bistudio.com/T163053)
* Fixed: Incorrect value for *numberOfDoors* in *Land_House_1W05_F* and *Land_House_1W10_F* config files - [FT-T164644](https://feedback.bistudio.com/T164644)
* Fixed: Incorrect Church inheritance - [FT-T169972](https://feedback.bistudio.com/T169972)
* Tweaked: View geometry of a few more structures: *House_1W03_F*, *House_2W03_F*, *House_2W04_F*, *House_2W05_F*, *IndustrialShed_01_F* and *u_House_Big_01_V1_F* - [FT-T146447](https://feedback.bistudio.com/T146447)
* Fixed: Issue related to occluders on Livonia civilian houses - [FT-T156396](https://feedback.bistudio.com/T156396)
* Tweaked: Config values for music track durations
* Fixed: "Beyond Hope - No Reprieve" Tac-Ops campaign mission script error when artillery support is not called on terrain
* Tweaked: Supply position of AL-6 drone
* Fixed: "Zeus" and "Firing From Vehicles" Showcases were not marked as belonging to their corresponding DLC
* Tweaked: Zeus DLC color was inconsistent in a few places (f.e. main menu icon hover)
* Tweaked: Vehicle threat and cost values adjusted

**ENGINE**

* Fixed: [Mission Event Handler](Arma_3__Event_Handlers#Mission_Event_Handlers "Arma 3: Event Handlers") arguments of type Object/Group/Script would become null after loading a savegame
* Added: Alternate syntax for [spawn](spawn "spawn") without arguments
* Added: [Script handle promises](Script_Handle#Promise_Handles "Script Handle")
* Fixed: Depth of Field post-processing effect could not be applied multiple times - [FT-T163827](https://feedback.bistudio.com/T163827)
* Fixed: Executing [allDiaryRecords](allDiaryRecords "allDiaryRecords")/[allDiarySubjects](allDiarySubjects "allDiarySubjects") after a diary change would block the visual update
* Fixed: Game freeze when holding down the PrintScreen key
* Added: *RVExtensionGGetR2TTexture*
* Added: "LaserTargetChanged" entity Event Handler - [FT-T163593](https://feedback.bistudio.com/T163593)
* Added: [objectParent](objectParent "objectParent") now returns the owner of LaserTargets - [FT-T163593](https://feedback.bistudio.com/T163593)
* Fixed: CarHorn type weapons did not work for Tank type vehicles - [FT-T192002](https://feedback.bistudio.com/T192002)
* Changed: Updated to XAudio 2.9
* Added: AnimationSource "pilotLight" - [FT-T193507](https://feedback.bistudio.com/T193507)
* Fixed: Dedicated Server would keep the [config file](Arma_3__Server_Config_File "Arma 3: Server Config File") locked for editing while it was running
* Added: "water" sound controller for CfgAmmo explosions - [FT-T154695](https://feedback.bistudio.com/T154695)
* Added: "damage" sound controller for transport vehicles - [FT-T130979](https://feedback.bistudio.com/T130979)
* Added: Live microphone playback while adjusting sensitivity in the audio options - [FT-T172191](https://feedback.bistudio.com/T172191)
* Changed: Dedicated Server no longer requires XAudio DLL files
* Changed: Audio input is now using Windows Audio Session API (instead of Windows Multimedia)
* Fixed: Audio input would get lost when switching the input device, and could not be recovered without a game restart (now automatically switches to a new device) - [FT-T172191](https://feedback.bistudio.com/T172191)
* Fixed: [worldName](worldName "worldName") would be lowercased after loading a save game - [FT-T193597](https://feedback.bistudio.com/T193597)
* Fixed: Entity config [Event Handlers](Arma_3__Event_Handlers "Arma 3: Event Handlers") for WeaponChanged/EpeContactStart/EpeContactEnd/EpeContact/LaserTargetChanged, did only trigger if there was also a scripted Event Handler of the same type - [FT-T193588](https://feedback.bistudio.com/T193588)

# 09-07-2025

*EXE rev. 153050 (game)*  
*EXE rev. 153050 (Launcher)*  
*Size: ~69 MB*

**ENGINE**

* Added: Support for *ARGB8888* PAA textures
* Added: *-keysFolder=* command line parameter
* Fixed: Helicopter will not land on a helipad that was placed on an object over sea surface - [FT-T193098](https://feedback.bistudio.com/T193098)
* Added: Ability to manipulate local wind - [FT-T192853](https://feedback.bistudio.com/T192853)
* Added: Script commands [attachChild](attachChild "attachChild"), [detachChild](detachChild "detachChild"), [childAttached](childAttached "childAttached"), [parentAttached](parentAttached "parentAttached"), [setJointDrivePosition](setJointDrivePosition "setJointDrivePosition"), [setJointDriveOrientation](setJointDriveOrientation "setJointDriveOrientation"), [setJointDriveLinearVelocity](setJointDriveLinearVelocity "setJointDriveLinearVelocity"), [setJointDriveAngularVelocity](setJointDriveAngularVelocity "setJointDriveAngularVelocity")
* Fixed: [Steam Game Recording](Arma_3__Steam_Game_Recording "Arma 3: Steam Game Recording") overrides in [description.ext](description.ext "description.ext") would not apply if the event was triggered before the mission was loaded

# 02-07-2025

*EXE rev. 153017 (game)*  
*EXE rev. 153014 (Launcher)*  
*Size: ~104 MB*

**DATA**

* Fixed: Recurring flashlight script error in the "Old Man" scenario
* Tweaked: Position of pylon proxies on UH-80 Ghost Hawk
* Tweaked: UH-80 Ghost Hawk & AH-99 Blackfoot with stub wings are now using ejector pylons for ASRAAM missiles
* Tweaked: Slightly moved position of pylon proxies on UH-80 Ghost Hawk with stub wings
* Added: Missing mirroring launch option on pylons for AH-99 Blackfoot with stub wings
* Fixed: Loadout preset on UH-80 Ghost Hawk with stub wings using incorrect variant of rockets
* Fixed: Color of flare effect on both signal and illumination flares
* Added: Rail for 1x Scalpel which looks better than the previous ejector
* Added: [DIK scan code](DIK_KeyCodes "DIK KeyCodes") defines for F16-F24 keys
* Tweaked: Restored DAGR missile on AH-99 in its default loadout - [FT-T192700](https://feedback.bistudio.com/T192700)
* Fixed: Penetration materials on the MH-80 fuel pod (thanks *Trager*)
* Fixed: AH-99 without pylons had still pylon collision with characters - [FT-T192733](https://feedback.bistudio.com/T192733)
* Fixed: Collision of characters with the external fuel pod
* Fixed: Missing collision of character with DAR/DAGR pods
* Fixed: Flare effect on both signal and illumination flares have proper colors now

**ENGINE**

* Fixed: Extreme slowdown (may look like a freeze) when the game has fewer CPU cores than it thinks it should have
* Tweaked: Improved performance of engine closing files that could have caused lag spikes in some cases (thanks thegamecracks)
* Added: Multithreaded loading of BISIGNs
* Fixed: PP Fisheye/DepthOfField did not work in *CfgOpticsEffect* - [FT-T163827](https://feedback.bistudio.com/T163827)
* Changed: Fisheye PP effect with reduced area now no longer squishes the image - [FT-T163827](https://feedback.bistudio.com/T163827)
* Added: *-cpuAffinity* command line parameter
* Fixed: Config parsing errors would be reported with the wrong line number if the file had empty lines at the start
* Added: *-cpuMainThreadAffinity* command line parameter
* Added: [getServerInfo](getServerInfo "getServerInfo") command now forwards the "PublicSettings" class from [server.cfg](Arma_3__Server_Config_File "Arma 3: Server Config File")
* Added: *OnMissionInit*/*OnMarkerCreated*/*OnHandleChatMessage* server-side events
* Added: [spawn](spawn "spawn") [server-side script](Arma_3__Server_Side_Scripting#Shared_Commands "Arma 3: Server Side Scripting") command
* Fixed: *mfdMaxUserValues* config entry was loaded too late (after MFDs were already initialized with a maximum of 50)
* Added: Option to *disableChannels* [Mission](Mission_Parameters "Mission Parameters") and [Server](Arma_3__Server_Config_File#Server_Options "Arma 3: Server Config File") parameter to disable map drawing and map marker placement from UI per chat channel
* Fixed: [fullCrew](fullCrew "fullCrew") was returning empty driver position for the static weapon
* Fixed: Difficulty option checkboxes were not saving correctly - [FT-T192324](https://feedback.bistudio.com/T192324)
* Fixed: [remoteExec](remoteExec "remoteExec") failing when used with #mission restart command - [FT-T190364](https://feedback.bistudio.com/T190364)
* Fixed: *stringtable.bin* would not fall back to "Original" > "English" > first language if the desired language is not included in the stringtable (thanks *thegamecracks*)
* Tweaked: [nearEntities](nearEntities "nearEntities") is now using an updated format for area definition, in line with the [inArea](inArea "inArea") format (thanks *thegamecracks*)
* Fixed: Possible crash when AI is repairing a vehicle (thanks *Emperor*)
* Fixed: High CPU load and possible freeze at game start after switching mods
* Fixed: Post processing effects *Sharpness*, *Resolution*, *DepthOfField* and *Fisheye* would get lost when changing video settings - [FT-T163827](https://feedback.bistudio.com/T163827)
* Fixed: Helicopters would not land on a helipad placed on an object (thanks *Ansible2*)
* Tweaked: MFD radar target filtering is now multithreaded
* Added: Enfusion crash reporter integration
* Fixed: AI would stop engaging the enemy after it is released from remote control - [FT-T179189](https://feedback.bistudio.com/T179189)
* Added: Extension "RVFeature_ArgumentNoEscapeString" feature flag for more efficient string passing - [FT-T184219](https://feedback.bistudio.com/T184219)
* Fixed: Network weapons desync when using [setUnitLoadout](setUnitLoadout "setUnitLoadout") - [FT-T167015](https://feedback.bistudio.com/T167015)

**LAUNCHER**

* Added: Launcher will now offer CDLC compatibility data mod when trying to join a CDLC server and not owning the CDLC - [FT-T186037](https://feedback.bistudio.com/T186037)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Dev-Branch_Change_Log_v2.21&oldid=378180>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Dev-Branch Change Logs](offline_stub "Category:Arma 3: Dev-Branch Change Logs")