ModuleSystemHeat is the main interface between part modules and the heat simulator. It has a few configuration options.

```
  MODULE
  {
    name = ModuleSystemHeat
    // Cubic metres
    volume = 15
    moduleID = sink
    iconName = Icon_Tank
  }
```

* `moduleID`: the name of this module. Must be unique on the part. 
* `volume`: the amount of volume this part provides to the heat system. More volume = more thermal inertia, things will heat up and cool down at a slower rate
* `iconName`: the icon for the system in the UI. Options are 
  * *Icon_Tank*: fuel tank icon, used for coolant tanks
  * *Icon_Radiator*: radiator, used for radiators
  * *Icon_Gears*: gears, used for converters
  * *Icon_Atom*: atom, used for fusion reactors and engines
  * *Icon_Nuke*: nuclear trefoil, used for nuclear reactors and engines
  * *Icon_Drill*: drill, used for harvesters
  * *Icon_Exchanger*: heat exchanger, used for heat exchangers
  * *Icon_Snow*: snowflake icon, used for cryogenic fuel containers
