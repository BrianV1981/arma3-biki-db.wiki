From Bohemia Interactive Community

Categories: [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

# How to make a Userconfig:

Some quick notes from what I learned while trying to use it for a mission.
(a.k.a. What I wish somebody had written already) *--MaHuJa*

The **\userconfig** folder should be located in the root Arma 3 game directory, typically in your main Steam folder, \Steam\steamapps\common\Arma 3\

**Description.ext**

```
class X
{
	#include "\userconfig\MY_addon\Somefile.hpp"
};
```

**\userconfig\MY_addon\Somefile.hpp**

```
class Y
{
	key = value;
};
```

**Use:**

_userConfigValue [=](a___b) <getNumber> (<missionConfigFile> [>>](config_greater_greater_name) "X" [>>](config_greater_greater_name) "Y" [>>](config_greater_greater_name) "key");

Skipping class X means the user could introduce anything into the description.ext
Note that #include WILL fail with a CTD if the somefile.hpp doesn't exist.

[missionConfigFile](missionConfigFile "missionConfigFile") is used when the mission does the include from description.ext
[campaignConfigFile](campaignConfigFile "campaignConfigFile") is similar but for a campaign
[configFile](configFile "configFile") is about the "global config" of unit types, vehicle types, and so on - this is the area added to by addons.

Retrieved from "<https://community.bistudio.com/wiki?title=userconfig&oldid=329122>"

[Categories](offline_stub "Special:Categories"):

* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")