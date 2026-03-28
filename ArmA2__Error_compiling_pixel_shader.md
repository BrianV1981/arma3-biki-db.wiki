From Bohemia Interactive Community

(Redirected from [ArmA2: Error compiling pixel shader](index "ArmA2: Error compiling pixel shader"))  

Category: [ArmA 2: Troubleshooting](offline_stub "Category:ArmA 2: Troubleshooting")

You're probably running the Official Arma 2 Beta modfolder named "beta", while you did not adjust your shortcut appropriately
e.g:

```
"C:\Program Files\Bohemia Interactive\Arma 2\arma2.exe" -mod=beta
```

should be:

```
"C:\Program Files\Bohemia Interactive\Arma 2\beta\arma2.exe" -mod=beta
```

"Start in" must be:

```
"C:\Program Files\Bohemia Interactive\Arma 2"
```

Or remove beta from the -mod= parameter

Also, please make sure the -mod= parameter is clean:

bad:

```
-mod=beta;test;
```

good:

```
-mod=beta;test
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Error_compiling_pixel_shader&oldid=175849>"

[Category](offline_stub "Special:Categories"):

* [ArmA 2: Troubleshooting](offline_stub "Category:ArmA 2: Troubleshooting")