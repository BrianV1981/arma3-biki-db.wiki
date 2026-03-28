From Bohemia Interactive Community

Category: [Arma 2: Patches & Updates](offline_stub "Category:Arma 2: Patches & Updates")

### ARMA 2 UPDATE 1.08

Copyright (c) 2010 Bohemia Interactive. All rights reserved.

This free update is sponsored by Sprocket <http://www.sprocketidea.com/>, the online store where you can buy Arma 2 and other games directly from the developers.

### Download Mirrors

<http://arma2base.de/include.php?path=download&contentid=2868>

<http://mirror.dyneslott.com/arma2/ARMA2Patch_1_00_to_1_08.zip> - [md5sum](http://mirror.dyneslott.com/arma2/md5sum)

<http://www.pcpilot.hu/armed-assault-2/armed-assault-2-patch-1.08.html>

<http://www.patches-scrolls.de/armed_assault_2.php#108>

<http://www.armedassault.info/index.php?game=1&cat=patches&id=40>

<http://www.filefront.com/17505656/ARMA2Patch_1_00_to_1_08.zip>

<http://kamran.cc/ARMA2/ARMA2Patch_1_00_to_1_08.zip>

<http://www.atomicgamer.com/files/88713/arma-2-patch-1-0x-to-1-08>

<http://www.gamerslifeline.com/download-armed-assault-2-arma-2-v1-00-1-07-to-v1-08-pc-patch-323mb/>

<http://www.multiupload.com/8PSHFH4RUU>

<http://worthplaying.com/article/2010/11/11/news/78165/>

<http://armacenter.pl/pliki/patche/ARMA2Patch_1_00_to_1_08.zip>

<http://www.defconservers.com/game-server-patch.html>

<http://vbau.co.uk/?page_id=88> (vbau.co.uk) (Germany)

### SYSTEM REQUIREMENTS

* ANY ORIGINAL VERSION OF ARMA 2 from 1.05 (including the Steam version, note that Verify file cache and autoupdate will not work properly until the full 1.07 is also out directly on Steam)

* DirectX 9 from February 2010 or newer is required and should be updated during the patching process automatically as needed or you can update your version of DirectX from www.microsoft.com/windows/directx/

### HOW TO INSTALL THE PATCH

* Run the patch exe to apply the patch setup automatically.

* It will install all content of the patch to the folder with your Arma 2 installation (default is C:\Program Files\Bohemia Interactive\Arma 2 or Bohemia Interactive\ArmA2).

* Please note that it is not possible to rollback to a previous version after the installation of this patch, only a full reinstall of the game is possible, if you want to keep your previous version you may want to backup the entire game installation folder before applying this patch.

### Version 1.08 Highlights

* Numerous stability and functionality fixes and improvements
* Added many new scripting commands and event-handlers
* Various visual optimizations
* AI behaviour related fixes and improvements

### Changelog

Engine 1.07-1.08 Changelog

* New: Free camera can be locked to plain objects like trees.
* New: New MP UI for Create Game (both host and remote).
* Fixed: Fps degradation when vehicles collided with rocks (*-dead link-*)
* New: -skipintro command line option to disable loading menu cutscenes.
* Optimized: File cache memory handling is now faster.
* Changed: foreach variable _index renamed to _forEachIndex
* Fixed: Stop firing at vehicle crew once it is dead. (*-dead link-*)
* Fixed: Rpt file no longer created in local settings when -profile is used (*-dead link-*)
* Fixed: Some texture or model files not loaded from mod paths starting with @. (*-dead link-*)
* Fix: Flooding of RPT file by "Cannot find Object" and similar messages after client disconnection.
* New: Scripting command HostMission.
* FIX: Engine crash with diag_log versus %
* New: MP Diagnostics logged into the mpStatistics.log file at the end of mission.
* New: VSync config option
* New: GetResolution script function
* New: forEach: variable _index added to retrieve the position of _x within the Array
* New: getVariable: default value can be defined
* Changed: Preprocessor error no longer terminates the game.
* New: getTerrainHeightASL script function
* Fixed: Reduced z-fight in scopes.
* New: event handler "fired" returns magazine name and object of projectile.
* Fixed: Slow animation step on some buildings (doors on LHD,..)
* Fixed: Alpha blend in fog.
* New: mergeConfigFile script function
* Fixed: Heads of distant soldiers were sometimes invisible (*-dead link-*)
* Fixed: Fired EH (*-dead link-*)
* Fixed: Person - helicopter collision not causing helicopter damage, (*-dead link-*)
* New: setSimpleTaskTarget script function
* Fixed: SetIdentity (relate to 73319)
* Fixed: Ammo created with createvehicle inflicts no "hit" damage
* Fixed: My own shots no longer causing stress.
* New: WeaponAssembled, WeaponDisassembled events
* Fixed: Nearby units are notified of vehicles created by CreateVehicle command immediately now.
* Fixed: AI helicopters hovering too high when deploying troops on transport unload WP.
* Improved: Animation interpolation no longer shortening hands.
* Fixed: Relative formation command (advance/fallback/flank) now working as expected.
* Improved: AI mounting vehicles or catching up with formation covering a bit less to move faster.
* New: Expansions possibly registered in Windows Registry (by some future setups) are loaded and available through ModLauncher. When used with -mod commandline the prefix '%' should be used, such as -mod=%someInstalledMod.
* New: added addWeaponCargoGlobal, addMagazineCargoGlobal, addBackpackCargoGlobal
* Improved: Improved helicopter AI formation flying and collision avoidance.
* Fixed: MPEvents were not synchronized to clients after respawn.
* Fixed: leaveVehicle no longer unassigns units from other groups (*-dead link-*)
* Changed: Event handlers evaluation, EH are now processed after simulation.
* Fixed: AI soldier unable to fire at targets below or above itself (*-dead link-*)
* New: addBackpackCargo script function
* New: Multiplayer Event MPRespawn synchronized on all clients but triggered only on the client where respawn happens.
* Fixed: Client had problems taking weapon from remote vehicle (supply target was handled locally)
* New: Multiplayer Event Handlers MPKilled and MPHit. Their event handlers are synchronized over network to be the same on all clients. Moreover, when the MPKilled or MPHit event occurs it is triggered on all clients, ie it works in a global manner. Use them by new scripting commands [addMPEventHandler](addMPEventHandler "addMPEventHandler"), [removeMPEventHandler](removeMPEventHandler "removeMPEventHandler") and [removeAllMPEventHandlers](removeAllMPEventHandlers "removeAllMPEventHandlers").
* Fixed: Join group changes unit's side
* Changed: Airplanes parallax HUD disabled, can be enabled by "enableParallax" in config
* Fixed: execVM with a zero sized file has frozen the game.
* Fixed: Switching vision mode with fire mode
* Fixed: AI equipped with TI see through smokes
* Fixed: Commanding units with aiming deadzone
* Fixed: crash on server when loading ban.txt
* Fixed: crash in Ka52 while player as gunner
* Fixed: Shadows sometimes disappeared, esp. when sun was behind a player.
* Improved: changed tank AI driver behaviour
* New: Better clients bad CDKey checking on server.
* Fixed: Crash with AI leaving vehicle with GetOut EH (*-dead link-*)
* Fixed: Client with bad CD key is kicked off from server instead of being politely asked to disconnect.
* Fixed: Airplanes HUDs projected into infinity.
* Improved: Tracers visible in all directions.
* Fixed: Unable to connect to servers with equalModRequired.
* Fixed: AI stuck while in combat/stealth mode
* New: Explosive shells penetrate bushes;
* Fixed: FireAtPosition aimpoint
* Fixed: Multiplayer on LAN was crashing when GameSpy server was unavailable.
* New: GameSpy modhash key contains list of mods hashes and is used to check there are additional mods on server missing on client (yellow icon in UI).
* New: Mods contents hashes are compared instead of mods lists when equal mods are required on server.
* Fixed: Commandline -mod behavior, active Mods list in UI, ModLauncher UI dialog with better mods detection and handling.
* Fixed: Terrain shadows were too short (*-dead link-*)
* New: [getWeaponCargo](getWeaponCargo "getWeaponCargo"), [getMagazineCargo](getMagazineCargo "getMagazineCargo"), [getBackpackCargo](getBackpackCargo "getBackpackCargo") script commands
* Experimental: TCMalloc used as a memory allocator.
* New: Aircraft now auto-trims at high speed to prevent climbing.
* Improved: More 3D/2D resolution ratios (8:7 and 6:5) added.
* Fixed: Transport waited for dead unit to get out.
* Fixed: NV tracers visible in TI (*-dead link-*)
* Fixed: Decreased tank sliding.
* Fixed: Sonic Cracks and Tracers not working in multiplayer
* Optimized: Frame rate stutter near complex walkable objects (like low rock walls) caused by grass computations.
* Fixed: crew getting killed in vehicles driving from hill/slope
* Fixed: Audio unsupported sample frequency error
* Fixed: IRStrobe (*-dead link-*)
* Fixed: 3D editor - creating of logic center failed (*-dead link-*)
* Fixed: Unit in vehicle could not open gear in map.
* Fixed: client freezes when accessing ammobox (*-dead link-*)
* Fixed: No volume drop on distance with weapon click, car horn and etc. (*-dead link-*)
* Fixed: Dead player bodies disappeared after respawn.
* New: Repair vehicle and deactivate satchel charge action for engineer.
* Fixed: EEIncomingMissile event parameter
* New: Added scripting function disableTIEquipment.
* New: Artillery computer; Fire at position AI command; enableEngineArtillery script command
* Fixed: Surface sound in infinite terrain (*-dead link-*)
* Fixed: AI vision was not affected by light sources.
* Fixed: Birds were heard inside of a closed vehicle.
* Fixed: Scripting command isFlatEmpty did not work with non-zero third coordinate. (*-dead link-*)
* Fixed: TI was red instead of B/W with some settings and graphics cards.
* Fixed: Night vision simulation was not simulating color sensitivity and blue shift in dark scenes.
* Fixed: Disabled debugging message "Added texture headers from file"
* Fixed: Av8 unable to takeoff from Chernarus NE airstrip (*-dead link-*)
* Fixed: Fog and sky colors did not match when dark.
* Fixed: Moon rotates when moving camera (*-dead link-*)
* Fixed: Stars no longer visible through terrain with low view distance (*-dead link-*)
* Fixed: Improved game stability with a small page file.
* Fixed: Gun recoil in ironsights view was missing kick-back (*-dead link-*)
* Fixed: possible crash after mouse click to Prev/Next button in DisplayConfigureAction

For full information about the included changes between versions 1.00 and 1.08 please visit [Arma 2: Version History](Arma_2__Version_History "Arma 2: Version History").

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Patch_v1.08&oldid=347279>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Patches & Updates](offline_stub "Category:Arma 2: Patches & Updates")