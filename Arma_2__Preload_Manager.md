From Bohemia Interactive Community

Category: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

**Preload Manager** module defines *surely something*. But this is placeholder.

## Initialization

### Paths

Editor:

```
Modules (F7) > Preload Manager
```

Data:

```
ca\modules\Functions
```

(only in the config.bin)

### Editor setup

### What it is doing

the logic init code :

<onPreloadStarted> {
BIS_PRELOAD_ARRAY [=](a___b) [];
<textLogFormat>["PRELOAD_ Preload Manager - onPreloadStarted, _maxTime %1 timenow %2", _maxTime, <time>];
<startLoadingScreen> [<localize> "str_load_game", "RscDisplayLoadMission"];
};
<onPreloadFinished> {
<textLogFormat> ["PRELOAD_ Preload Manager - onPreloadFinished T %1", <time>];
<startLoadingScreen>["", "RscDisplayLoadMission"];
<endLoadingScreen>;
};

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Preload_Manager&oldid=328728>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")