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
- `moduleID`: Determines the ID of the module. Must be unique on the part. Is used by other modules to specify which instance of `ModuleSystemHeatColorAnimator` to target.

NOTES: More documentation needed!