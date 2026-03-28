From Bohemia Interactive Community

< [Dwarden](offline_stub "User:Dwarden")(Redirected from [Dwarden's Sandbox](index "Dwarden's Sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

## Technical & Performance

* Shift to utilization of multiple (n>1) cores for both server (preferred priority) and client (if possible at least used by engine for multithreaded file R/W operations) [Dwarden](offline_stub "User:Dwarden")

## Weapons Vehicles & Units

* 3D Iron Sight for grenade launcher M203 (M16A2 + M203, M4 M203, M4A1 203 ACOG, M16A4 GL, M16A4 M203 ACOG GL) and also GP-25 (AK-74+GP-25) (GL in mode w/o crosshair is nearly useless) [Dwarden](offline_stub "User:Dwarden")

## Dedicated Server

* Please add string **gamename** with value **armedass** into server's GameSpy 2 protocol query. This allows filter different games w/o *gamename* using same query port over longer timeframes (easier for coding query software). [Dwarden](offline_stub "User:Dwarden")

## Audio

* Ability to set number of 2D/3D sounds manualy via config files (1.00-1.05 hardcoded to 16 2D + 16 3D sounds ) to utilize power of high end audio cards. [Dwarden](offline_stub "User:Dwarden")

## MP

* Expands external sources (http/ftp forward/download) wish: [Dwarden](offline_stub "User:Dwarden")
  + Native support to uncompress (within ArmA engine) archive formats **GZIP, ZIP, [7z](https://en.wikipedia.org/wiki/7-Zip)** downloaded by ArmA engine from server or external source (smaller = faster + lower bw hit at server) [Dwarden](offline_stub "User:Dwarden")

* Data downloading info
  + add actual download speed information (in Bytes or KiloBytes per second ) [Dwarden](offline_stub "User:Dwarden")
  + add approx time to finish download (in Seconds / Minutes) [Dwarden](offline_stub "User:Dwarden")

* anti-TeamKill wishes: please create a TK counter with following features --[Dwarden](offline_stub "User:Dwarden")
  + 1) there should be points for TeamKill, TeamDamage, TeamVehicleDamage, TeamVehicleKill, TeamStructureDamage, TeamStructureKill etc. (each as server options) increasing TK counter [Dwarden](offline_stub "User:Dwarden")
  + 2) TK counter decreases over time (server option) [Dwarden](offline_stub "User:Dwarden")
  + 3) when TK counter reach max threshold value (server option) then player is auto-kicked (1st time, 2nd kick results into ban XY min. (server option)) [Dwarden](offline_stub "User:Dwarden")
  + 4) include victim vote (server option) Punish / Forgive / Nothing (empty vote), where punish double TK points and forgive removes TK points for that action against voting victim [Dwarden](offline_stub "User:Dwarden")
  + 5) each violation (counter increase) gives offending player warning via chat (no counter values given to avoid abuse) [Dwarden](offline_stub "User:Dwarden")
* Anti-spam feature (server option) --[Dwarden](offline_stub "User:Dwarden")
  + works same way like TK counter, with own max threshold (lines / words per time frame (server option)), decreases over time (server option) [Dwarden](offline_stub "User:Dwarden")
  + also can be configured against vote spamming (server option) [Dwarden](offline_stub "User:Dwarden")
  + offender is muted from channel(s) when reaching threshold (server option) [Dwarden](offline_stub "User:Dwarden")
* Voice chat / Custom sounds / Radio sounds related features--[Dwarden](offline_stub "User:Dwarden")
  + Icon + Name of player indicating that he is actually using voice chat (option-able, easiest to get own separated GUI window like Options one) [Dwarden](offline_stub "User:Dwarden")
  + ability to disable (mute) voice chat and/or custom sounds / radio sounds for each player separately [Dwarden](offline_stub "User:Dwarden")
  + ability to disable (mute) voice chat and/or custom sounds / radio sounds for squad / group / channel / all / etc. [Dwarden](offline_stub "User:Dwarden")
  + ability for server admin to globally mute voice chat and/or custom sounds for selected player [Dwarden](offline_stub "User:Dwarden")
* Interface suggestion for Chat History:--[Dwarden](offline_stub "User:Dwarden")
  + new standalone GUI window for Chat text messages and Engine info/warning etc. messages with 3 sub-sections: [Dwarden](offline_stub "User:Dwarden")
    - A) Combined (both chat and engine messages) [Dwarden](offline_stub "User:Dwarden")
    - B) Chat only [Dwarden](offline_stub "User:Dwarden")
    - C) Engine messages only (switchable via menu same way like Options) [Dwarden](offline_stub "User:Dwarden")
  + new key bind to show/hide this GUI window on the fly (of course can be closed by mouse or call by mouse, needs new menu entry Chat for mouse way) [Dwarden](offline_stub "User:Dwarden")

## Realism

* Weapon resting feature --[Dwarden](offline_stub "User:Dwarden")
  + ability to rest weapon (similar way like in game * [Red Orchestra: Ostfront 41-45](https://en.wikipedia.org/wiki/Red_Orchestra) at edges/tops of objects, obstacles, vehicles etc [Dwarden](offline_stub "User:Dwarden")
  + improves aim precision in similar way how "hold breath" but with way better stability [Dwarden](offline_stub "User:Dwarden")
  + there will be no breath penalty but resting prevents player from fast movement away from spot (similar delay like when standing up after laying on ground) [Dwarden](offline_stub "User:Dwarden")
  + this could be expanded to include deployable bid-pod (sniper rifles, LMGs, MGs) and tripod (HMGs etc.) with similar effect on aiming and similar penalties [Dwarden](offline_stub "User:Dwarden")

* Climbing over small objects / obstacles --[Dwarden](offline_stub "User:Dwarden")
  + Ingame there is already possible 'get over' for certain fence [Sahrani Eg,75] (yet it's nearly 1.0 m high) so similar animation may be used or improved from [Dwarden](offline_stub "User:Dwarden")
  + user then may trigger this movement at any obstacle/object lower than 0.5m [Dwarden](offline_stub "User:Dwarden")

* Visuals & UI [Dwarden](offline_stub "User:Dwarden")
  + Compass & watches in 3D mode (scenarios w/o map available, type of weather w/o visible sky): [Dwarden](offline_stub "User:Dwarden")
  + Ability to change theirs size & position on screen in 3D mode (similar like with map interface ones) [Dwarden](offline_stub "User:Dwarden")
  + Simple way example: 1st time pushed K = brings up Compass, 2nd time pushed K = minimalize and move to side, 3rd time pushed K = disable compass
    - Or even better full scale animation where soldier looks on watches & small compass on his hand [Dwarden](offline_stub "User:Dwarden")

## Unfinished

* MP - Mission downloading information ( *as now users are in 'blind' status while downloading mission or updating server data and that need change*
  + add maximal size of downloaded mission / server data block etc. (in Bytes or KiloBytes) [already in wishlist]

* Grass effect on horizont for distant observer--[Dwarden](offline_stub "User:Dwarden")
  + main problem became horizont - e.g. You are at hill peak but can't see anything due to grass yet AI/human in MP can clearly see Your head/body, solution: [Dwarden](offline_stub "User:Dwarden")
    - to avoid this problem game could utilize "blur" effects above such edge (hill top, terrain shift etc) for distant observer (no option to disable this in same way like grass) [Dwarden](offline_stub "User:Dwarden")
    - or faster and simple way : don't show anything from unit until it reach certain "value" e.g. ~0.5m above hilltop edge [Dwarden](offline_stub "User:Dwarden")
    - both ways needs game engine to check if there is any 'grass' rendered around targets which are observed by AI / player at that hilltop edge [Dwarden](offline_stub "User:Dwarden")

* AI changes --[Dwarden](offline_stub "User:Dwarden")
  + AI reactions need to be more chaotic with longer RND response times (instead of just do nothing / instant precise response) [Dwarden](offline_stub "User:Dwarden")
  + AI aim at longer distance `should be` less accurate, especially if target is moving or close/behind trees and bushes instead actual insta precision hits [Dwarden](offline_stub "User:Dwarden")

* Vehicles [Dwarden](offline_stub "User:Dwarden")
  + When vehicle's wheel pneu got damaged/shot thru and got another reserve pneu (like UAZ) add option to "exchange damaged pneu" [Dwarden](offline_stub "User:Dwarden")

Retrieved from "<https://community.bistudio.com/wiki?title=User:Dwarden/Sandbox&oldid=338160>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")