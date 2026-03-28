From Bohemia Interactive Community

Category: [Startup Parameters](offline_stub "Category:Startup Parameters")

These parameters can be configured by creating a new shortcut on your desktop and then adding the appropriate option.

For Arma 3 check this article: [Arma 3: Startup Parameters](Arma_3__Startup_Parameters "Arma 3: Startup Parameters")

**Example**

32bit

```
"C:\somePath\arma3battleye.exe" 2 1 0 -exe arma3.exe -malloc=tbb4malloc_bi -CpuCount=4 -ExThreads=7 -maxmem=3021 -maxVRAM=0
```

64bit

```
"C:\somePath\arma3battleye.exe" 2 1 0 -exe arma3_x64.exe -malloc=tbb4malloc_bi_x64 -CpuCount=0 -ExThreads=7 -maxmem=8192 -maxVRAM=0
```

## Available Parameters

ⓘ

[BattlEye](BattlEye "BattlEye") parameters must always be present before game parameters.

```
2 = Update check
1 = Game ID
0 = Show UI
```

```
-exe <program.exe> = name of the game executable file
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_arma3battleye.exe&oldid=363951>"

[Category](offline_stub "Special:Categories"):

* [Startup Parameters](offline_stub "Category:Startup Parameters")