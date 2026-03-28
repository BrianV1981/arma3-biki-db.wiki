From Bohemia Interactive Community

(Redirected from [sleep vs uisleep](index "sleep vs uisleep"))

[sleep](sleep "sleep") pauses the waiting when the game is paused, where [uiSleep](uiSleep "uiSleep") does not.

| [sleep](sleep "sleep") | [uiSleep](uiSleep "uiSleep") |
| --- | --- |
| // sleep 5; _t [=](a___b) <time> [+](_) 5; <waitUntil> { <time> [>=](a_greater__b) _t }; | // uiSleep 5; _t [=](a___b) <uiTime> [+](_) 5; <waitUntil> { <uiTime> [>=](a_greater__b) _t }; |

When the simulation is interrupted, [time](time "time") freezes, but not [uiTime](uiTime "uiTime"). Also [time](time "time") at the start of in *init.sqf* is often reported as 0, even if the mission has already started.

Retrieved from "<https://community.bistudio.com/wiki?title=sleep_vs_uiSleep&oldid=370501>"