This module implements a heatsink.
NOTES
- Similar effect can be achieved by adding parts with high loop volume.
- This is based on a module on a hidden part in SystemHeat, and thus documentation will likely be incomplete.

      MODULE
      {
        name = ModuleSystemHeatSink
        moduleID = sink
        systemHeatModuleID = sink
        maxHeatRate = 500

        HeatLightTransformName = Light1
        OnLightTransformName = Light2
    
        heatStorageMaximum = 1260000
        // Mass in KG
        heatStorageMass = 1000
        // in kJ/kg*K
        heatStorageSpecificHeat = 1.26
      }

- `moduleID`: ID of the Module. Must be unique on the part.
- `systemHeatModuleID`: Links the module to a given `ModuleSystemHeat`.
- `maxHeatRate`: Maximum heat transfer rate, in kilowatts (kW).
- `HeatLightTransformName`: Links a transform to to module when heating up(?).
- `OnLightTranform`: Links a transform to the enabling/disabling of the heatsink(?).
- `heatStorageMaximum`: Maximum amount of storable heat on the part. (Might be in kilowatts?).
- `heatStorageMass`: The mass of the coolant on the part, in kilograms.
- `heatStorageSpecificHeat`: The specific heat of the part(?), in kilojoules per kilogram per Kelvin (kJ/kg*K).