This module implements a basic radiator. It is derived from the stock ModuleDeployableRadiator, so inherits all of its properties, and adds a few more:

```
  MODULE
  {
    name = ModuleSystemHeatRadiator
    moduleID = radiator
    // ModuleSystemHeat instance to link to
    systemHeatModuleID = default
    // option: use deterministic temperatures
    // Power radiated per temperature
    temperatureCurve
    {
      key = 0 0
      key = 350 5
    }
  }
```

* `moduleID`: the ID of the module. Should be unique on the part. 
* `systemHeatModuleID`: links the part to a specific `ModuleSystemHeat`. If not specified, will use the first one found
* `temperatureCurve`: maps loop temperature to amount radiated. temperature is in K, radiation is in kW