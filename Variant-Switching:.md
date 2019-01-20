You can define in a model .cfg file variants of your model, whithout the need to export different .mu for each variant.

Features: 
* Deactivation of sub-meshes of an object (child gameObjects)
* You can retexture parts of the Object with different textures and apply new colors. (Builtin:/  textures are possible)
* You can specify a complete new mesh (.mu) to be used.  

Rules: 
1. The first variant specified is the default
2. If no variant is specified, the model will be used as-is.
3. Nothing needs to be specified, except for a name. 

`


	VARIANT 
	{
		name = SuperTest
		newMeshName = threshold6
	}
	VARIANT 
	{
		name = DisableTest
		deactiateTransforms = default
	}
	VARIANT 
	{
		name = TextureTest
		TextureSet
		{		`
			transforms = default
			texture = BUILTIN:/ksc_exterior_terrain_ground
		       color = 0.}`64,0.73,0.171,0.728999972
		}
	}	




