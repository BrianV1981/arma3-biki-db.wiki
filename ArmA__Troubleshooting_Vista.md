From Bohemia Interactive Community

(Redirected from [ArmA: Troubleshooting Vista](index "ArmA: Troubleshooting Vista"))  

Category: [ArmA: Armed Assault: Troubleshooting](offline_stub "Category:ArmA: Armed Assault: Troubleshooting")

Unofficial, unsupported troubleshooting page for Windows Vista 32-bit and Windows Vista 64-bit.

This information is until now current with Patch: **v1.08hotfix**

# Getting ArmA to run properly on Vista

* Install all updates available from Windows Update
* Install DirectX9/10 Redistributable (Links: [Guru3d](http://downloads.guru3d.com/download.php?det=1321))
* Install one of the latest ATI or Nvidia drivers available (Links [ATI](http://www.ati.com), [NVIDIA](http://www.nvidia.com) and [Guru3d](http://downloads.guru3d.com/))
* Install Vista SP1 (when released) OR pre-SP1 hotfixes [940105](http://support.microsoft.com/kb/940105), [936710](http://support.microsoft.com/kb/936710), [938194](http://support.microsoft.com/kb/938194) and [938979](http://support.microsoft.com/kb/938979)
* Adjust [ArmA shortcut](ArmA__Startup_Parameters "ArmA: Startup Parameters") to include -maxmem=512

# Known Issues and Resolutions

## 64-bit Windows with 4GB RAM, black loading screen

This issue should be fixed in [ArmA Beta Patch 1.15](ArmA_Beta_Patch_1.15 "ArmA Beta Patch 1.15")

If you are not comfortable installing beta patched and you prefer to wait for a regular patch released, you can try following workarounds meanwhile:

* You can run windowed mode with the -windowed switch. (or use ArmaLauncher)
  + The resize arrows for the window do not appear but you can still adjust the size.
  + If you have issues adjusting the size or wish to manually set the windowed resolution, open your Arma.cfg file and manually set the values for winW and winH. Arma.cfg is located in %userprofile%\Documents\Arma\Arma.cfg
* Fullscreen mode: Limit your System Memory to 3GB by a simple change of settings and a reboot:
  + Press windowskey+R, and run msconfig
  + At the boot tab, pick advanced options and put maximum memory to 3072
  + Reboot
  + You can also revert the setting by above method to get your full 4GB back
* More methods might be listed soon, together with a method to get a selection screen at system boot up to pick "Normal Operation" and "Limited to 3GB"
* You could add this selection by using command-line tool (administrator-privileges needed) BCDEdit with following commands:
  + bcdedit /copy {current} /d "Limited to 3GB"
  + bcdedit /set {Insert given new entry ID here} truncatememory 3221225472
* More info on boot parameters available below, in the [Related Links](#Related_Links) section

## D3DX9_30.dll Not Found

* Check [above](ArmA__Armed_Assault__Troubleshooting_Vista#Getting_ArmA_to_run_properly_on_Vista "ArmA: Armed Assault: Troubleshooting Vista") for the DirectX9/10 redistributable, this resolves this issue.

## When shutting down the game, you get a bluescreen "Process has locked Pages"

* This is a problem confirmed with X-Fi cards and their drivers. [Driver Release 2.15.0004](http://ccftp.creative.com/manualdn/Drivers/AVP/10319/0x0E4E812A/SBXF_PCDVT_LB_2_15_0004.exe) or [2.15.0002](http://downloads.guru3d.com/download.php?det=1646) resolves this issue
* Otherwise, You can add the startup parameter -dsound to [ArmA Shortcut](ArmA__Startup_Parameters "ArmA: Startup Parameters") but other weird sound problems might arise in that case.

## After a shortwhile I get weird textures and models

* Make sure you have adjusted your startup shortcut to include -maxmem=512, in some cases it might be necessary to tweak it further back. Try 384.

## Unable to connect to any servers, or game locks up when going to multiplayer list

* Make sure your Windows Firewall allows ArmA.exe
* Make sure that (if installed) other firewall applications allow ArmA.exe access
* Make sure that your router/modem also allows ArmA's outgoing UDP ports towards the internet

# Related Links

## Current Forum Discussion Thread

* [BIS Forums Vista Troubleshooting thread, the one and only](http://forums.bistudio.com/showthread.php?t=63474)

## Resources

* [Windows XP & Vista Boot parameters explained](http://msdn.microsoft.com/en-us/library/ff542290.aspx)

## Old Forum Discussion Threads

**Note:** Most of these are outdated and the proper information has been substracted and processed in this wiki

* *Vista Black load screen?* (dead link)
* *Vista Compatibility* (dead link)
* *Instant crash, game does not even load (Vista 64)* (dead link)
* *Got my ArmA working properly on Vista/8800GTS* (dead link)
* *Connection issues in Vista* (dead link)
* *Hotfix for Vista related to out of memory errors* (dead link)
* *Nvidia drivers 163.44 and Vista 32/64 bit Hotfix* (dead link)
* *Vista64 w/4gig of ram black screen **FIX** (dead link)
* *Any Fix for Black Screen Vistax64* (dead link)
* *To help all Vista & 8800 users read here!* (dead link)
* *No problems with Vista* (dead link)
* *Windows Vista with ATI Graphics Card* (dead link)
* *Vista 32 bit Problems* (dead link)
* *Vista and Sound Issues* (dead link)
* *8800 ultra vista 64 problem* (dead link)
* *Vista x64 + Radeon X1900XT unplayable* (dead link)
* *Microsoft releases Vista performance fix packs* (dead link)
* *FIX Memory errors back to desktop (VISTA)* (dead link)
* *Vista 64Bit* (dead link)
* *Armed Assault Vista X64 issues* (dead link)
* *TrackIR 4 Vista* (dead link)
* *Speed up SATA Hard Drives in Windows Vista* (dead link)
* *Vista Performance Tip* (dead link)
* *Windows Vista or d3dx9_30.dll* (dead link)
* *8007000e Error in Vista* (dead link)
* *Vsync and Vista* (dead link)
* *Vista or Patch issue when trying to launch?* (dead link)

# See Also

* [System Requirements](ArmA__System_Requirements "ArmA: System Requirements")

Retrieved from "<https://community.bistudio.com/wiki?title=ArmA:_Armed_Assault:_Troubleshooting_Vista&oldid=363766>"

[Category](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Troubleshooting](offline_stub "Category:ArmA: Armed Assault: Troubleshooting")