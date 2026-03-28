From Bohemia Interactive Community

[![Banner biki.jpg](/wikidata/images/2/25/Banner_biki.jpg)](offline_stub)

# # I. Download and play

The OAC files are available via **Yoma Addon Sync 2009** (YAS).

Please always refer to the [FAQ](OAC_FAQ "OAC:FAQ") first in case of questions and unclear parts.

## HTTP Download

You can browse the [OAC](http://oac.quest-link.net/yas/oac/) or [ACEIP](http://oac.quest-link.net/yas/aceip/) YAS repository via browser  
via these links and download files by hand as well.

## Step by step download and install guide

**Here is a step by step guide.**

Please head over to the *OAC forum* (dead link) if questions remain after the guide.

### Install Yoma Addon Sync

First please download and install the *latest version of YAS* (dead link).

Launch Yoma Addon Snyc 2009 once the installation is complete.

### Configure ArmA settings

Next you should check **Settings** to verify if it found your ArmA directory.  
Normally this works automatically.

[![](/wikidata/images/thumb/d/d0/Oac_yas_1_configure_arma_location.png/600px-Oac_yas_1_configure_arma_location.png)](offline_stub)

Configure the arma location

### Add the OAC YAS server

Once you have downloaded and installed YAS, add a **new server** with following data:

* Server name: **OAC YAS Server**
* Auto config URL: **<http://oac.quest-link.net/yas/oac/oac.7z>**
* (Optional) Hompage: **<http://oac.armaholic.eu>**

**As alternative** head to the *OAC filebase* (dead link), download the .yas files and add  
the server profiles by opening the .yas files with the Yoma Addon Sync 2009 app.

[![](/wikidata/images/7/75/Oac_yas_2_add_new_server.png)](offline_stub)

Click add 'new server' button.

[![](/wikidata/images/thumb/1/19/Oac_yas_3_configure_server.png/600px-Oac_yas_3_configure_server.png)](offline_stub)

Configure the OAC YAS server settings

### Brief OAC YAS server file overview

There are quite a few different items available:

* Missions (SP and MP)
* Campaigns
* Additional files (OFP music, face replacements)
* CWR compatibility addons
* P85 replacement addons
* Many community replacement addons

Just to give you a rough idea for the start.

### Download the desired files

Lets start getting the files now.

1. Next switch to **Download addons** tab.
2. Click on **Check for addons**. It will look what files are available on the YAS server   
   and already checks, if you have the files already in your arma folder.
3. Once the check is done, select all the files you want to download.  
    By default all files are selected, apart from these you already have (in the correct version).  
   In the center left part you can filter the folders, in the center  
   you can de-/select individual files.  
   In the top right you see the overall download size in KB/MB.
4. Once you are happy with your selection, hit the "Download addons" button and  
    wait for the download to finish. Yoma Addon Snyc will automatically download  
    all files from the server to your ArmA folder and create the mod folders.
5. You can select download a few files at first, and select more in the second go  
   to download more items of interest.

⚠

Do NOT forgot to load the modfolders.  
Use your favorite launcher application or create links yourself.  
Read next what you need to use as modfolder paths.

[![](/wikidata/images/8/81/Oac_yas_4_select_download_tab.png)](offline_stub)

Select the download tab

[![](/wikidata/images/thumb/e/e2/Oac_yas_5_select_files_and_download.png/600px-Oac_yas_5_select_files_and_download.png)](offline_stub)

Select the desired files and hit download

### Detailed OAC YAS server file overview

⚠

Note that OAC uses subfolders for modfolders.  
Make sure to add the whole modfolder path after the mod parameter.

Required packages to run OAC:

* x\oac\oac_core

Required if no other islands are used:

* userconfig
* x\aceip  
  (@aceip is the old path)

ACEIP files can be downloaded [here](ACE_IslandPack#Download "ACE:IslandPack").

Optional OAC addons:

* campaigns
* missions\OAC
* mpmissions
* x\oac\oac_optional_additions
* x\oac\oac_optional_cwc_res_music

### Modfolder loading order

#### Beta Patches

beta always first - always.

```
-mod=beta;...
```

#### Queens Gambit

DBE1 always first (exception beta). QG is **not required** for OAC.

```
-mod=DBE1;...
```

#### OAC

OAC always last:

```
-mod=...;x\oac\oac_core;
```

#### Islands

* ACE Island Pack

x\aceip just before OAC ones:

```
-mod=...;x\aceip;x\oac\oac_core;
```

* Other community CWC island conversions
  + CWR Malden requires [CWR](Cold_War_Rearmed__Demo "Cold War Rearmed: Demo").
  + CWR Winter Kolgujev requires [CWR Adddons](Cold_War_Rearmed__Addons "Cold War Rearmed: Addons") and x\oac\oac_replacements_cwr.
  + SgtAce Everon runs out of the box.

```
-mod=...;cwr;x\oac\oac_replacements_cwr;x\oac\oac_core;
```

#### Optional files

The optional OAC modfolders in this order

```
-mod=...;x\oac\oac_optional_cwc_res_music;x\oac\oac_optional_additions;x\oac\oac_replacements_units;x\aceip;x\oac\oac_core;
```

* oac_optional_cwc_res_music
* oac_optional_additions
* oac_replacements_units

#### CWR

CWR and oac_replacements_cwr in this order and before any other modfolders

```
-mod=DBE1;CWR;x\oac\oac_replacements_cwr;x\oac\oac_replacements_islands;...;x\oac\oac_core;
```

## Update OAC

Just run YAS again, connect to the OAC YAS server and download all newer/updated files.  
The application will sort the rest for you automatically.

## Replacement addons

Note that you need to download the base addons yourself for the optional unit and vehicle replacements.

More information about [optional unit and vehicle replacements](OAC_ReplacementAddons "OAC:ReplacementAddons").

## Replacement islands

[CWR](CWR "CWR") and CWR addons offer a beautiful Malden and Winter Kolgujev. You are very   
much recommended to use them. For Everon you have to use [SAP Everon](http://forums.bistudio.com/showpost.php?p=1274180) - must have!

## Play OAC with CWR

We are happy to announce that you can now combine OAC with [CWR](CWR "CWR").

### Instructions

1. Download [CWR](Cold_War_Rearmed__Demo#DOWNLOAD_MIRRORS "Cold War Rearmed: Demo") and install.
2. Download [CWR Addons](Cold_War_Rearmed__Addons#DOWNLOAD_MIRRORS "Cold War Rearmed: Addons") and install.
3. Move **CWR_Ed_T80.pbo** of CWR to a new folder called **#backup**.
4. Load **OAC** along with **x\oac\oac_replacements_cwr** and **CWR**.

### Important notes

Load the **CWR** and **x\oac\oac_replacements_cwr** folders first, like:

Required modfolders:

```
-mod=CWR;x\oac\oac_replacements_cwr;x\aceip;x\oac\oac_core;
```

⚠

You may not load aceip and CWR at the same time!  
Either use ACEIP or SAP Everon plus CWR demo.

With all OAC replacements and additional OAC modfolders:

```
-mod=CWR;x\oac\oac_replacements_cwr;x\oac\oac_optional_cwc_res_music;x\oac\oac_optional_additions;x\oac\oac_replacements_islands;x\aceip;x\oac\oac_replacements_units;x\oac\oac_core;@
```

# Back to OAC Home

[The seven roads to OAC - subpage link overview](OAC_Project#Subpage_link_overview "OAC:Project")

Retrieved from "<https://community.bistudio.com/wiki?title=OAC:DownloadAndPlay&oldid=349970>"