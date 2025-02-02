This module implements a basic engine.

    MODULE
    {
        name = ModuleSystemHeatEngine
        moduleID = engine
        systemHeatModuleID = engine
        engineModuleID = thruster
        systemPower = 1000

        systemOutletTemperature = 1000
        temperatureCurve
        {
            key = 0 1.0
            key = 1000 1.0
            key = 2000 0.0
        }
    }

* `moduleID`: the ID of the module. Should be unique on the part.
* `systemHeatModuleID`: links the part to a specific `ModuleSystemHeat`. If not specified, will use the first one found
* `engineModuleID` determines which engine or engine mode this module links to. If the engine is multimode, then the `engineModuleID` must equal which engine mode it will link to in `MultiModeEngine`
* `systemPower`: determines the engine's waste heat output, measured in kilowatts. 
* `systemOutletTemperature`: determines the nominal operating temperature of the engine, measured in K.
* `temperatureCurve`: maps loop temperature to engine operational status. temperature is in K. 1.0 determines the engine can operate at the given temperature, 0.0 determines that the engine cannot operate at the given temperature.