	MODULE
	{
		name = ModuleSystemHeatColorAnimator
		moduleID = exampleColor
		includedTransformList = exampleLights, exampleGlow
		animRate = 1
		shaderProperty = _TintColor
		redCurve
		{
			key = 0 0
			key = 1 1
		}
		greenCurve
		{
			key = 0 0
			key = 1 1
		}
		blueCurve
		{
			key = 0 0
			key = 1 1
		}
		alphaCurve
		{
			key = 0 0
			key = 1 1
		}
	}
- `moduleID`: determines the ID of the module. Must be unique on the part, and is necessary for Modules such as `ModuleSystemHeatRadiator` and `ModuleSystemHeatFissionFuelContainer`.

NOTES: More documentation needed!