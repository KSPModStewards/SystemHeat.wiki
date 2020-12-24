# System Heat

This mod tries to build a cleaner, more predictable system for handling thermal management than the stock KSP Core Heat mechanic, which is obtuse and painful to use. 

The overall concept is as follows:
* Parts can add heat to or consume heat from a vessel's cooling system
* The vessel's cooling system is split into **Cooling Loops** that include some or all of the vessel's parts.
* Each **Cooling Loop** functions independently

## Cooling Loops

A **Cooling Loop** is a set of Parts that are connected together to distribute heat. An example might be a nuclear reactor and four radiators, or really any combination of heat producing or removing parts. Any number of loops can be created on a ship.

A **Cooling Loop** has properties, they can be Basic (part of base mod scope and transparent to players) and Advanced (more related to the system internal)
* Loop Temperature (Basic)
* Volume (Advanced)
* Heat Capacity (Advanced)

All Parts involved in the loop share the same Loop Temperature. This temperature value should be used to perform thermal effects on the modules, like
* Reactors melting down at high temperature
* Radiators becoming less or more efficient
* ISRUs not functioning well when overheated
* Cryogenic tanks boiling off when overheated
Because of the shared nature of the Loop Temperature, it becomes important to engineer the vessel such that systems that are vulnerable to high temperatures are on different Cooling Loops than systems that operate at high temperatures. 

Some of the Loop Parameters are examined below

### Loop Temperature

A loop wants to be at a nominal temperature. The nominal temperature is a weighted average of the PartModules involved in adding heat to the loop, potentially by the formula:

`T_loop_nominal = sum(module_temp * module_power)/sum(module_power)`

The temperature of the loop is a function of the net heat balance of the loop at a given time.
* If the heat consumption is equal to production, the loop will trend toward nominal temperature
* If the heat consumption is higher than production, the loop will trend toward low temperature
* If the heat consumption is lower than production, the loop will trend upwards in temperature

Loop Temperature is an important player-transparent property and needs to be visualized.

### Loop Volume

A loop's volume represents the amount of coolant that is in a loop and influences the rate of change of temperature. All components of a loop add volume to it without any other player interaction. It is calculated by:

`volume_loop = sum(volume_module)`

In this way, a large loop with a lot of items in it will be a bit more thermally stable. There may be scope for "coolant tanks" in the future that could allow the player to modify loop volume. 

Loop Volume is not a player-transparent property and will not be clearly visualized. 

### Heat Capacity

A loop's heat capacity affects how fast the loop will change temperature and is effectively an abstraction of what heat transfer method is used. This is a config value only. Advanced usage might allow this to change in the future.  

Heat Capacity is not a player-transparent property.

## Model

### Vessel Integrator

A vessel-level integrator will be responsible for handling initialization, vessel updates and loop creation/modification.

### Loop Integrator

A loop-level integrator will be responsible for communicating with the appropriate part modules and doing the actual thermal simulation

### PartModules

A few PartModules are anticipated

**ModuleSystemHeat**

* Paired with one or more functional PartModules that want to interact with the loop
* One for each PartModule that wants to behave functionally separate from another on a part, eg, 5 ISRU processors might share a single instance of this module, but a nuclear engine might want to have one instance for heat production and one for exhaust
* Methods for functional PartModules to add/remove heat, change temperature, 
* Handles configuration of the source/sink
* Holds loop-relevant data


Example configuration
```
name = ModuleSystemHeat
// Configuration
volume = 500
baseTemperature = 500
moduleID = reactorModule
moduleTitle = Localized Name
// Saved Data
currentLoopID = 0
currentLoopTemperature = 502
currentFlux = 5500
```


**ModuleSystemHeatRadiator**

* A radiator that plugs into the system

**ModuleSystemHeatConverterAdapter**

* An adapter that allows a ModuleResourceConverter or ModuleResourceHarvester to work with the system
