From Bohemia Interactive Community

Category: [Arma 2: Multiplayer](offline_stub "Category:Arma 2: Multiplayer")

🕖

This information is **obsolete**. Reason: Some information below refers to Armed Assault - beware of ArmA/Arma 2.

This article covers some of the aspects of the dedicated server for [Arma 2](offline_stub "Category:Arma 2").

Some of the information on this page covers beta versions of the software and documentation.

This software is released under end user agreement terms as the original game so you should agree with the terms of the end user agreement of Arma 2 as found in the manual before installing and using this software.

## Installation

We recommend using 2 GHz machine, with 512 MB RAM and a 1 Mbps upload network bandwidth.

You need a Microsoft Windows XP/2000/Vista/2008/Seven computer to run a dedicated server, yet a version of Linux server is also available.

The rest of this section covers installation on a Windows computer. For installation on a Linux computer see the [Linux section](ArmA__Dedicated_Server#Linux "ArmA: Dedicated Server").

There are two possible ways to install the dedicated server. When you have installed the Arma game, you can use the main executable (arma2.exe) with the command line argument [–server](ArmA__Startup_Parameters "ArmA: Startup Parameters") to start a dedicated server. While this is easy, it requires the Arma 2 DVD to be present in the drive during server operation and also original serial number. (However with the latest patch version 1.05 the DVD is no longer needed.).If you want to run a server without the DVD and serial number, you have to use the standalone dedicated server executable.

The latest version of this executable is always available from the [Downloads section](ArmA__Dedicated_Server#Downloads "ArmA: Dedicated Server").

To install a standalone server

* Install the corresponding version of the game on any machine (you will need the Arma 2 DVD for this)
* Add the arma2server.exe/arma2oaserver.exe file to the same directory as Arma2.exe/Arma2OA.exe. Copy your already installed Arma2/Arma2OA directory on to the server.
* Create a configuration file for your server. See [server config](Arma_3__Server_Config_File "Arma 3: Server Config File") for further information.

## Installing a patch on the dedicated server

To install a patched version on the dedicated server, you can either install the patch on some machine with the full game installed and then transfer the full patched game, or you can download the patch to the dedicated server, make sure there exists a registry entry on the server so that the patch can find the game location, verify the CD key, and apply the patch directly on the server.

The registry entry can be created by exporting a registry key **HKEY_LOCAL_MACHINE\SOFTWARE\Bohemia Interactive Studio\ArmA** from the machine where the game is installed. The file should look like this:

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Bohemia Interactive Studio\ArmA]
"KEY"=hex:xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx
"MAIN"="C:\\Program files\\Bohemia Interactive\\ArmA"
```

To install updates on **Windows Server 2003** (64bit) and all the other options have not worked please try this work around instead you will still need to edit the paths **"Main"="C:\\Your\\ArmA\\Path\\ArmA"**

ⓘ

The installer might use PATH instead of default MAIN key, this is unstandard fix and might not work with latest patches

Windows server 2003 (64bit)

```
Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Bohemia Interactive Studio]
[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Bohemia Interactive Studio\ArmA]
"Main"="C:\\Program files\\Bohemia Interactive\\ArmA"
"PATH"="C:\\Program files\\Bohemia Interactive\\ArmA"
"KEY"=hex:xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx,xx
```

## Startup Options

**Example**

```
"ArmA_Server.exe -config=server.cfg -netlog -port=2302 -mod=hisky"
```

```
-config= <----Specifies the config file to use. See server config
-mod=    <----extra command to run folder mods
-netlog  <----command to record traffic from the game server in BI format (requires 1.02 and above)
-port=   <----Port for the server to listen on.
-world=  <----start another default world
-noland  <----unknown functionality (in player mode it removes all land textures and turns it grey)
-ranking=<filename>   <----path for game stats log (new in 1.07)
-pid=<filename>       <----specifies a file to write the server's PID (process ID) to. The file is removed automatically when the server is stopped
```

## Server Crashes

In the event of a server crash, please help [BI](BI "BI") to fix the problem by sending the crash files **arma.rpt** and **arma.bidmap** files that will be created on each crash. For the location of these files and where to send them to, see [Crash Files](Crash_Files "Crash Files").

## Server Security

There are several settings you might want to consider which improve the security and integrity of the dedicated server which are found in the [server config](Arma_3__Server_Config_File "Arma 3: Server Config File").

## Server Administration

You can administer the server as a player through various [Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands"). It is also possible to remotely administer the server through [BattlEye's RCon](BattlEye#RCon "BattlEye") administration tool

## Banning

To ban a user you have to know their unique online ID (called Player ID). This can be checked in the players overview screen ('P' key) during the game, or with the #userlist command. To ban a user you have to add their Player ID to file ban.txt residing in the main ARMA directory. If there is no such file there, create a new one. The format of ban.txt is a plain ASCII text list of decimal Player IDs delimited with space, tabulator or end-of-line characters.

## Firewall issues

By default the Armed Assault server is reporting to Gamespy and it also uses the Gamespy server to negotiate a NAT traversal. If this does not work reliably for you (e.g. when running behind very strict firewall), you may need to open and/or forward following incoming ports:

```
port  	UDP (used for game)
port+1	UDP (used for server reporting)
port+3	UDP (used for VoN transmissions)
```

Following outgoing ports need to be open as well:

```
port 	UDP (used for game)
port+3	UDP (used for VoN transmissions)
```

Default value of port is **2302**, but you may change it by -port command line argument.

## Proxy issues

You may enforce proxy server used to download xml squad page etc. Using the value **"proxy"** in [server config](Arma_3__Server_Config_File "Arma 3: Server Config File").

## Performance Tuning Options

See [Server Basic Config file](basic.cfg "basic.cfg").

## Running Server as a Service

You may also consider running the Arma 2 server as a service, and enabling automatic restart in case of crash.
In this case, you may want to disable DrWatson crash monitoring utility on your computer, as it often prevents the server to shutdown properly (by displaying a message box that requires an operator to confirm application termination).

A **HowTo** for user-defined services can be found at <http://support.microsoft.com/kb/137890/en-us>. This **How-To** is only utilized on Windows 2000/NT systems.
For the article on Windows Server 2003 onwards, please reference this article: <http://support.microsoft.com/kb/251192/en-us?p=1>.

## Linux

Linux dedicated servers are also supported.

A first description of how-to setup an ArmA linuxserver has been posted on the official BI forums. You may follow these few steps that illustrate a setup on a Debian-based machine:

1. follow all instructions of readme
2. edit startupfile "armaserver" and change vars, fitting for your system
3. start server manually (command: ./server). Now the player directory should be created.
4. stop server with `Ctrl` + `C`
5. edit player/player.armaprofile
6. create and edit a arma.cfg (all lowercase! ) in main directory of arma
7. run server via ./armaserver start
8. have fun!

Please note that you can create other users than the standard *player* to configure different quality settings. All you need is an directory named <username> and therein a <username>.armaprofile as the configuration file. Then simply start the server with the optional parameter -name=<username>.

When you're a Linux beginner and encounter problems without adequate error messages, then your distribution is probably missing necessary packages.

For instance Unbuntu hardy 8.04 LTS amd64 (64bit) Desktop:

* package build-essential (11.3ubuntu1) and all of it is required packages for the ArmA install script to work

* package ia32-libs (2.2ubuntu11) and all of it is required packages for the Arma 32bit server application to run on the 64bit operation system.

In case your linux distribution does not have a package set of libraries like the ia32-libs are, I managed to get the server running on Archlinux 64bit
by installing the following packages as 32bit versions:

- glibc

- gcc-libs

- libstdc++5

- zlib

In case you encounter "Server died, waiting to restart..." instantly after the server was created, you may have SElinux enabled. (Fedora Core)

#### Number of open files limit

If you are running some mods and/or have a lot of missions on the server, you will hit the limit of open files allowed. This is a Linux/Unix specific issue.
There are different settings you may need to tweak.

For once you may need to tweak the system-wide setting for max-files-open (See [link](http://www.cyberciti.biz/faq/linux-increase-the-maximum-number-of-open-files/)).
Then you might still need to allow the individual user that runs the Arma server to open enough files. The standard setting on Ubuntu 11.0 64-Bit was 1024 which might be too low.

Solution: Change /etc/security/limits.conf.

To raise this limit for every user put the following in at the bottom and save:

```
* soft nofile 4096
* hard nofile 4096
```

### Remarks

1. Follow the "readme.txt"
2. To execute "install" the compiler "gcc" plus it is so called "build-essentials" are needed. You can try executing "install". If there are errors like "stdio.h missing etc." then install the package "build-essentials".
3. Try "./server" first and read the messages on the command line to get an idea whether the server is running or not. Check the directory for any files like "core.*" and read the "log.*.txt" file to get an idea if there's any problem.
4. Edit
   1. "arma2.cfg", see also [basic.cfg](basic.cfg "basic.cfg")
   2. "server.cfg" = Config setting in "arma2server", see also [server config](Arma_3__Server_Config_File "Arma 3: Server Config File")
   3. "player/player.arma2profile", see also [server.armaprofile](server.armaprofile "server.armaprofile")

## Downloads

### Arma 2: Operation Arrowhead

#### Linux

**Extract or Unpack a TarBall File**

```
$tar jxvf a2oa-server-x.xx.xxxxxx.tar.bz2
```

change to directory DIR

```
$tar jxvf a2oa-server-x.xx.xxxxxx.tar.bz2 -C /home/bob/arma2oa/bin/
```

Release table

| Stages | Version | Downloads |
| --- | --- | --- |
| Official | v1.54.72898 | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.54.72898.tar.bz2) |
| Beta | v1.55.75619 | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.55.75619.tar.bz2) |
| Beta | v1.56.76188 | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.56.76188.tar.bz2) |
| Official | v1.57.76894 | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.57.76894.tar.bz2) |
| Beta | [v1.57.76934](http://forums.bistudio.com/showthread.php?112027-ARMA-2-Operation-Arrowhead-Linux-Dedicated-server-1-57-76894-amp-beta-1-57-76934) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.57.76934.tar.bz2) |
| Beta | [v1.57.77737](http://forums.bistudio.com/showthread.php?113905-A2OA-Linux-Server-Beta-1-57-77737) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.57.77737.tar.bz2) |
| Beta | [v1.58.78554](http://forums.bistudio.com/showthread.php?115506-A2OA-Linux-Server-beta-1-58-78554) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.58.78554.tar.bz2) |
| Official | [v1.59.79548](http://forums.bistudio.com/showthread.php?116854-A2OA-Linux-Server-beta-1-59-79548) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.59.79548.tar.bz2) |
| Beta | [v1.59.84216](http://forums.bistudio.com/showthread.php?124498-A2OA-Linux-Server-beta-1-59-84216) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.59.84216.tar.bz2) |
| Beta | [v1.59.84426](http://forums.bistudio.com/showthread.php?124792-ARMA-2-OA-beta-build-84426) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.59.84426.tar.bz2) |
| Beta | [v1.59.85663](http://forums.bistudio.com/showthread.php?124790-A2OA-Linux-Server-beta-1-59-85663) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.59.85663.tar.bz2) |
| Beta | [v1.60.86521](http://forums.bistudio.com/showthread.php?127918-ARMA-2-OA-Linux-Server-beta-1-60-86521) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.86521.tar.bz2) |
| Beta | [v1.60.86912](http://forums.bistudio.com/showthread.php?128289-ARMA-2-OA-Linux-Server-beta-1-60-86912) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.86912.tar.bz2) |
| Beta | [v1.60.87345](http://forums.bistudio.com/showthread.php?128772-ARMA-2-OA-Linux-Server-beta-1-60-87345) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.87345.tar.bz2) |
| Beta | [v1.60.87357](http://forums.bistudio.com/showthread.php?128774-ARMA-2-OA-Linux-Server-beta-1-60-87357) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.87357.tar.bz2) |
| Official | [v1.60.87589](http://forums.bistudio.com/showthread.php?129036-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-87589) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.87589.tar.bz2) |
| Beta | [v1.60.89986](http://forums.bistudio.com/showthread.php?132226-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-89986) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.89986.tar.bz2) |
| Beta | [v1.60.90909](http://forums.bistudio.com/showthread.php?132719-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-90909) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.90909.tar.bz2) |
| Beta | [v1.60.92364](http://forums.bistudio.com/showthread.php?133828-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-92364) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.92364.tar.bz2) |
| Beta | [v1.60.93167](http://forums.bistudio.com/showthread.php?134992-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-93167) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.93167.tar.bz2) |
| Beta | [v1.60.93400](http://forums.bistudio.com/showthread.php?135232-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-93400) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.93400.tar.bz2) |
| Beta | [v1.60.93616](http://forums.bistudio.com/showthread.php?135616-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-93616) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.93616.tar.bz2) |
| Beta | [v1.60.94342](http://forums.bistudio.com/showthread.php?136616-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-94342) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.94342.tar.bz2) |
| Beta | [v1.60.94743](http://forums.bistudio.com/showthread.php?137098-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-60-94743) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.60.94743.tar.bz2) |
| Alpha | [v1.62.95577](http://forums.bistudio.com/showthread.php?138230-Linux-1-62-95577-alpha) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.95577-Alpha.tar.bz2) |
| Alpha | [v1.62.95946](http://forums.bistudio.com/showthread.php?138842-Linux-1-62-95946-alpha) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.95946.tar.bz2) |
| Alpha | [v1.62.96458](http://forums.bistudio.com/showthread.php?139496-Linux-server-1-62-96458-alpha) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.96458.tar.bz2) |
| Alpha | [v1.62.96687](http://forums.bistudio.com/showthread.php?139765-Linux-server-1-62-96687-alpha) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.96687.tar.bz2) |
| Beta | [v1.62.97035](http://forums.bistudio.com/showthread.php?140211-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-97035) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.97035.tar.bz2) |
| Beta | [v1.62.97240](http://forums.bistudio.com/showthread.php?140355-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-97240) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.97240.tar.bz2) |
| Beta | [v1.62.97755](http://forums.bistudio.com/showthread.php?141135-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-97755) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.97755.tar.bz2) |
| Beta | [v1.62.98099](http://forums.bistudio.com/showthread.php?141665-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-98099) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.98099.tar.bz2) |
| Beta | [v1.62.98874](http://forums.bistudio.com/showthread.php?142421-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-98874) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.98874.tar.bz2) |
| Beta | [v1.62.98939](http://forums.bistudio.com/showthread.php?142686-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-98939) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.98939.tar.bz2) |
| Beta | [v1.62.100000](http://forums.bistudio.com/showthread.php?143578-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-100000) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.100000.tar.bz2) |
| Beta | [v1.62.101906](http://forums.bistudio.com/showthread.php?146369-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-101906) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.101906.tar.bz2) |
| Beta | [v1.62.102451](http://forums.bistudio.com/showthread.php?146816-ARMA-2-Operation-Arrowhead-Linux-Server-beta-1-62-102451) | [Download](ftp://downloads.bistudio.com/arma2.com/update/a2oa-server-1.62.102451.tar.bz2) |

#### Windows

:   Official: 1.62 is available from [Arma 2 Official Web Site](http://www.arma2.com/index.php?option=com_rokdownloads&view=file&Itemid=20&id=803%3Aarma-2-combined-operations--operation-arrowhead--reinforcements-patch-1&lang=en)

:   Beta: Newer builds are included in the Arma 2:OA beta patches available [here](http://www.arma2.com/beta-patch.php).

### Arma 2

#### Linux

* **Official**: v1.11 is available from [Arma 2 Official Web Site](http://www.arma2.com/index.php?option=com_rokdownloads&view=file&Itemid=20&id=765%3Aarma-2-linux-standalone-server-1-11&lang=en)

#### Windows

:   Official: v1.11 is available from [Arma 2 Official Web Site](http://www.arma2.com/index.php?option=com_rokdownloads&view=file&Itemid=20&id=777%3Aarma2-patch-1&lang=en)

:   From v1.05 and beyond the window dedicated server exe is part of the client patch. Just move the **arma2server.exe** with the **according dta folder contents** to your server.

## See Also

[ArmA Server Configuration](ArmA__Server_configuration "ArmA: Server configuration")

[Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands")

[ArmA Community Tools](ArmA__Community_Tools#Multi_Player "ArmA: Community Tools")

[ArmA Version History](ArmA__Version_History "ArmA: Version History")

[Arma 2 Version History](Arma_2__Version_History "Arma 2: Version History")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Dedicated_Server&oldid=364556>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Multiplayer](offline_stub "Category:Arma 2: Multiplayer")