From Bohemia Interactive Community

Category: [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault")

[![](/wikidata/images/thumb/5/53/joystickaxis.jpg/300px-joystickaxis.jpg)](offline_stub)

Joystick axes

Since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/22px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.02") [1.02](offline_stub "Category:Introduced with Armed Assault version 1.02 (page does not exist)") you can adjust the sensivity of your joystick. There are sixteen values handling the sensitivity. These values can be found in the user's ARMAPROFILE file, in the userfolder created at game installation, in these lines :

```
joystickSensitivity [] = {
	0.500000,0.500000,0.500000,0.500000,0.500000,0.500000,1.000000,1.000000,
	0.500000,0.500000,0.500000,0.500000,0.500000,0.500000,1.000000,1.000000
};
```

The first eight values are for the positive of the axes and the last eight values for the negative part.
The numbers in this example are corresponding to the circle numbers on the picture (you cant configurate the circle 3.
It is the full left/right/up/down position and makes the helicopter react as it).

```
joystickSensitivity[] = {
	AXIS_X_POS,AXIS_Y_POS,AXIS_Z_POS,ROT_X_POS,ROT_Y_POS,ROT_Z_POS,SLIDER_1_POS,SLIDER_2_POS,
	AXIS_X_NEG,AXIS_Y_NEG,AXIS_Z_NEG,ROT_X_NEG,ROT_Y_NEG,ROT_Z_NEG,SLIDER_1_NEG,SLIDER_2_NEG
};
```

The given values are transformed with:

```
value = pow(raw_value, 1 / sensitivity)
```

Retrieved from "<https://community.bistudio.com/wiki?title=Joystick_Sensivity_Adjusting&oldid=353795>"

[Category](offline_stub "Special:Categories"):

* [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault")