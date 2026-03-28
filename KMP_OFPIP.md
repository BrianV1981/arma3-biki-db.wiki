From Bohemia Interactive Community

Welcome to the **OFP Island Pack((OFPIP))** project by the [OFP Island Pack Team](#OFP_Island_Pack_Team).

## Bug reporting

Please post bugs related to OFPIP only at the *OFPIP @ dev-heaven* (dead link).

Please keep your bug reports **as specific and as precise as possible**.  
Adding **screenshots**, **videos** or the errors from the [arma.RPT](arma.RPT "arma.RPT") help to visualize
the problem.

Recommended tools for recording:

* [GameCam](http://www.planetgamecam.com/?locid=download)
* [Fraps](http://www.fraps.com/download.php)
* [Howie's Quick Screen Capture Tool](http://www.howiesfunware.com/loadSideBarMiscSoftware)

## OFP Island Pack

### Summary

With the permission of each original author you find the most popular community created islands of Operation Flashpoint as well the [Operation Flashpoint](offline_stub "Category:Operation Flashpoint") islands [Everon](Everon "Everon"), [Malden](Malden "Malden"), [Kolgujev](Kolgujev "Kolgujev") and [Nogova](Nogova "Nogova") of [Operation Flashpoint: Resistance](Operation_Flashpoint__Resistance "Operation Flashpoint: Resistance") playable in [ArmA](offline_stub "Category:ArmA: Armed Assault").

### Features

#### v1.0

* No dependencies. You can load them with any other addon or MOD.
* Tested in MP / dedicated server.
* Replaced all possible objects/buildings with an ArmA/Arma 2 counterpart. The others objects/buildings have been converted to ArmA as part of the (OFPIP) addons.
* Uses OFP:Res Nogova vegetation for best performance/look.
* Replaced the 'block forest objects' with 'single tree pattern'. (click for screenshot)
* Forest trees can be brought down by explosions.
* Forest trees slow down vehicles, yet can be brought down.
* Single ground texture technology - several to choose from via client side config. You can even assign each island a texture individually.
* High quality SAT texture:
  + Snow SAT by the-f.
  + Trava SAT by Rg.
  + Nordic SAT by Rg (single SAT texture with mask and four HQ textures).
* Armed Assault clutters
* Arma 2 clutters

### OFPIP World List

* OFPIP **Abel** by *Bohemia Interactive and Codemasters*
* OFPIP **Cain** by *Bohemia Interactive and Codemasters*
* OFPIP **Eden** by *Bohemia Interactive and Codemasters*
* OFPIP **Noe** by *Bohemia Interactive and Codemasters*
* OFPIP **OFP World** by *Bohemia Interactive and Codemasters*

* OFPIP **Clarkisland** by *Phaeden*
* OFPIP **Elephanthead** by *Phaeden*
* OFPIP **Gaia** by *Phaeden*
* OFPIP **Highlands** by *Phaeden*
* OFPIP **Isladestella** by *Phaeden*
* OFPIP **Lakemartin** by *Phaeden*
* OFPIP **SamakHills** by *Phaeden*

* OFPIP **Canyonda** by *Pierre W.*
* OFPIP **Nabukonodexa** by *Pierre W.*

* OFPIP **Messor** by *Reaper*
* OFPIP **Occasus** by *Reaper*

* OFPIP **Torment_valley** by *Barn*
* OFPIP **Trinity** by *Brent a.k.a Buggs*
* OFPIP **Havelte** by *Coolhand*
* OFPIP **Anilym** by *cowardheart*
* OFPIP **Freya** by *HeinBloed*
* OFPIP **Avignon** by *Jakerod*
* OFPIP **73Eastings** by *Calm Terror*
* OFPIP **Sandy_rocks** by *Mr Bean*
* OFPIP **Ivtiliac** by *Narpal*
* OFPIP **Saru** by *Schuschs*
* OFPIP **Atlantis_gold** by *Scipio*
* OFPIP **Virovitica** by *Skalpel*
* OFPIP **Sontonagh_district** by *Smiley_Nick*
* OFPIP **Uwar_desert** by *ThruYerStErNuM*
* OFPIP **Skye** by *Waterman*
* OFPIP **Leusderheide** by *Wouter*

### Terrain Grid Size

All islands have 50 terrain cell size.

#### 128

* Virovitica

#### 256

* Abel
* Anilym
* Atlantis Gold
* Avignon
* Cain
* Eden
* Freya
* Gaia
* Havelte
* Ivtiliac
* Leusderheide
* Nabukonodexa
* Noe
* Sandy Rocks
* Saru
* Skye
* Sontonagh District
* Torment Valley
* Trinity

#### 512

* 73eastings
* Canyonda
* Clarkisland
* Elephanthead
* Highlands
* Isladestella
* Lakemartin
* Messor
* Occasus
* Samakhills

#### 1024

* OFP World
* Uwar Desert

[![](/wikidata/images/thumb/c/ce/ACE_IslandPack_OFPWorld.JPG/300px-ACE_IslandPack_OFPWorld.JPG)](offline_stub)

OFP World layout

[![](/wikidata/images/thumb/2/27/Aceip_singletree_forest.jpg/320px-Aceip_singletree_forest.jpg)](offline_stub)

Woods drawn on the map

### Integrated missions

OFPIP has several missions integrated.

#### Vehicle DM

//TODO
This mission is a rather simple **Vehicle DM** with a focus on fast and fun play.

One of the key features is that it auto integrates available vehicle addons into the mission.

## Download

### OFPIP core package

#### Installer

#### 7z Package

You can extract the exe version above just fine with 7z.

#### OFPIP Yoma Addon Sync 2009 Server

* Server name: **OFPIP YAS Server**

//TODO

* (Optional) Homepage: KMP:OFPIP

Get Addon Sync 2009 *here* (dead link).

### Big SAT package

#### Installation

//TODO

* Unpack the 7z file into some modfolder like .\arma2\@ofpip_sat\addons and load the OFPIP along.

* Activate the **RG_SAT_TRAVA** or **OFPIP_SAT_SNOW** define in the .\arma2\userconfig\ofip\ofpip_select_texture.hpp for the desired island(s).

#### 7z Package

//TODO
ofpip_sat_2008_02_25.7z (251 MB) - Mirrors:

## Installation

### Preface

⚠

NEVER ever put addons (pbo files) in the arma2\addons folder!

### Installer

Simply execute the binary you downloaded before and follow onscreen instructions.

### 7z package

//TODO
Unpack the exe file with RMB extract into the **.\arma2** folder itself.  
The result is:

* .\arma2\@ofpip
* .\arma2\userconfig\ofpip
  + ofpip_hide_island_in_island_list.hpp
  + ofpip_select_texture.hpp
  + ofpip_select_texture_custom.hpp
* .\arma2\userconfig\ofpip\ofpip_config
  + ofpip_t_definitions.hpp
  + ofpip_t_rvmat_base.hpp
  + ofpip_t_rvmat_stuff.hpp
  + ofpip_t_rvmat_with_mask.hpp
  + ofpip_t_rvmat_without_mask.hpp

### OFPIP YomaTools Server

### Stay up to date (included automatic updater)

//TODO
The OFPIP offers an unique updating system which allows you to stay always up to date with the latest OFPIP version.

1. Go to **.\arma2\@ofpip\tools**.

2. Run **Update OFPIP and vehicle DM**.

3. Follow on screen instructions.

As alternative you can update with the OFPIP YomaTools Server.

## Additional information

#### HowTo switch ground textures

1. Go to **.\arma2\userconfig\ofpip**.
2. Open the **ofpip_island_select_texture.hpp** file with a text editor. You can chose the texture you want to apply to the specific island.
3. At the very end you have the list of **available textures**.
4. Replace the UPPERCASE string, like ARMA_BLATO, with a new one for the desired island.

⚠

Do NOT change anything else!

```
#ifdef OFPIP_MALDEN
 #define ARMA_BLATO
#endif
#ifdef OFPIP_KOLGUJEV
 #define ARMA_LESLIST
#endif
#ifdef OFPIP_EVERON
 #define ARMA_LESJEH
#endif
#ifdef OFPIP_NOGOVA
 #define ARMA_TRAVA
#endif
```

//TODO
You can check the different textures in the [OFPIP Texture Settings Gallery](offline_stub "KMP:OFPIP:Texture Settings Gallery (page does not exist)") in the BIKI or download the *ACEIP Texture Settings Gallery* (dead link) as screenshots.

#### HowTo enforce the same texture in MP play

//TODO

1. Have [verifySignatures](ArmA__Addon_Signatures "ArmA: Addon Signatures") active on your server.
2. On your server ONLY the **OFPIP_v*.*.bikey** may remain in a keys folder.  
   You have to remove the  **OFPIP_client_can_choose_texture_settings_v*.*.bikey** from any keys folder or your server completely.
3. Go to **.\arma\@ofpip\addons**.
4. Move the **ofpip__client_can_choose_texture_settings.pbo** to **.\arma\@ofpip** (one folder higher).

A client has to do points 3 and 4 in able to play.

#### Standard setup - files overview

//TODO

### Server key file

//TODO
Included in the release package.

The **.bikey** file are needed only on the dedicated server in .\arma2\keys.

To have the key(s) inside .\arma2\@ofip\keys should work as well.

**Separate download**:

**Important**: To allow custom ground textures you need both keys on the server!

### BISign

//TODO
Included in the release package.

The **.bisign** files are needed both on the dedicated server and client
in .\arma2\@ofpip\addons for each PBO, if a server only allows to join only with signed files.

**Separate download**:

Extract the package inside the .\arma2\@ofpip\addons folder.

### Linux server

For better readability the files still use case sensitivity.

⚠

Do not forget to make all files lower case only on a Linux server machine!

### FAQ

#### I have problems with the download / the download is never complete?

Please use the free [freedownloadmanager](http://www.freedownloadmanager.org) to download the file.

#### How can I remove OFPIP v1.0 completely from my computer?

//TODO

* Files
  + $DESKTOP\Play ArmA With ${PRODUCT_NAME}.lnk
  + $DESKTOP\Play ArmA (Beta) With ${PRODUCT_NAME}.lnk
  + .\arma\ofpip uninst.exe
  + .\arma\@ofpip
  + .\arma\dta\userconfig\ofpip_select_texture.hpp
  + .\arma\dta\userconfig\ofpip_select_texture_custom.hpp
  + .\arma\dta\userconfig\ofpip_config\ofpip_t_definitions.hpp
  + .\arma\keys\ofpip_*.bikey
* Startmenu
  + ofpip
* Registry
  + HKLM Software\ofpip\OPFIP
  + HKLM Software\Microsoft\Windows\CurrentVersion\Uninstall\OFPIP

#### Does the 'userconfig' folder have to be moved into the dta folder?

No, it should be like this:

```
.\arma2\userconfig\ofpip
```

Please refer to [Standard setup - files overview](#Standard_setup_-_files_overview).

#### The OFPIP updater says "File not found or site error..."

Probably not available on this mirror.

Run it again or use the direct download of the patch listed on the BIKI page @ [Installer](#Installer).

#### How to use the SAT pack

//TODO

```
When I use to add SAT pack, will they instantly replace other textures 
and make sat-texture as default? Or how to use it together WITH Signature-checking?
```

No you have to activate them.
Please read {{Link|#Installation 2|Big SAT package # Installation]] and [HowTo switch ground textures](#HowTo_switch_ground_textures).

The SAT have his own key found *here* (dead link). BIsign files are included in the download package itself.

## Credits

### Tools

* **Mikero** for the superb pbodll tools.
* **Spooner** for the outstanding OFP to ArmA island conversion tool **Roller**.
* **Dschulle, Rom, Snake Man** for the excellent WrpTool.

### Island designers

* **Bohemia Interactive and Codemasters** for 'Everon', 'Kolgujev', 'Malden' and 'Nogova' islands.
* **Barn** for the 'Torment_valley' island.
* **Brent a.k.a Buggs** for the 'Trinity' island.
* **Coolhand** for the 'Havelte' island.
* **cowardheart** for the 'Anilym' island.
* **HeinBloed** for the 'Freya' island.
* **Jakerod** for the 'Avignon' island.
* **Calm Terror** for the '73Eastings' island.
* **Mr Bean** for the 'Sandy_rocks' island.
* **Narpal** for the 'Ivtiliac' island.
* **Phaeden** for 'Clarkisland', 'Elephanthead', 'Gaia', 'Highlands', 'Isladestella', 'Lakemartin' and 'Samakhills' islandS.
* **Pierre W. aka PIWI56** for 'Canyonda' and 'Nabukonodexa' islands.
* **Reaper** for 'Messor' and 'Occasus' islands.
* **Schuschs** for the 'Saru' island.
* **Scipio** for the 'Atlantis_gold' island.
* **Skalpel** for the 'Virovitica' island.
* **Smiley_Nick** for the 'Sontonagh_district' island.
* **ThruYerStErNuM** for the 'Uwar_desert' island.
* **Waterman** for the 'Skye' island.
* **Wouter** for the 'Leusderheide' island.

### Addon designers

* **Agent Smith** for the 'AGS_build', 'AGS_inds', 'AGS_port', 'F3WX_O1' addons.
* **Lester** for the 'aef_reallights' addon.
* **OFP_Pupsi** for the 'anjaddon1' addon.
* **USMC Sniper** for the 'art_bd' addon.
* **Bkm Mod** for the 'bkm_balkan' addon.
* **Iva from Bkm Mod** for the 'bkm_objects' addon.
* **MiG and PowerSlide** for the 'fml_objects' addon.
* **HeinBloed** for the 'freya' addon.
* **Miles Teg** for the 'ob73east' addon.
* **bk1276** for the 'rksl-netpack-uk' and 'rksl-netpack-us' addons.
* **Team Yankee** for the 'tmyk_bridges' addon.
* **Barn** for the 'tormobj' addon.

### Texture designers

* **Bohemia Interactive**
* **CAT_SHIT_ONE**
* **Gummi**
* **Hund [Zeus]**
* **NVidia**
* **Phaeden (WGL/ACE Mod)**
* **Rg**
* **Sgt.Ace**
* **Symbiot**
* **Wouter**

### OFP Island Pack Team

* the-f
* kju

## Change log

### 2009-00-00 v0.00

Retrieved from "<https://community.bistudio.com/wiki?title=KMP:OFPIP&oldid=369466>"