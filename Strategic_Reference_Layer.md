From Bohemia Interactive Community

(Redirected from [Strategic Reference Layer](index "Strategic Reference Layer"))  

Categories: [Stubs](offline_stub "Category:Stubs")[Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=Arma_2:_Strategic_Reference_Layer&action=edit).*

**Strategic Reference Layer** module (also referred as **SRL**) automatically defines locations given some markers, and store them in its variables.

## Initialisation

### Paths

Editor:

```
Modules (F7) > Strategic Reference Layer
```

Data:

```
ca\modules\strat_layer
```

### Editor Setup

1. Insert marker(s) named BIS_SRL_x - x as a number, starting from 1, numbers must follow, e.g BIS_SRL_1, BIS_SRL_2, etc.

The markers types and colors are used to define the locations type and side.

* Markers used are the ones from H.Q to Depot.
* Marker color are used as follow:
  + blue = west
  + red = east
  + green = resistance
  + any other = civilian.

### Optional Parameters

None.

Get module variables:
_types [=](a___b) BIS_SRL_mainScope <getVariable> "types";

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Strategic_Reference_Layer&oldid=347050>"

[Categories](offline_stub "Special:Categories"):

* [Stubs](offline_stub "Category:Stubs")
* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")