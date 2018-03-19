This Module lets you replace the Shader and the Textures of any Mesh. 

You can access builtin textures as listed [here](https://github.com/GER-Space/Kerbal-Konstructs/wiki/KSC-materials-and-internal-textures) when using the BUILTIN:/ prefex

You can see the list of all shaders [here](https://github.com/GER-Space/Kerbal-Konstructs/wiki/Shaders-in-KSP)

Any Parameter not specified will be ignored, so only use these you need

    MODULE
    {
        // Mandatory, always the same
        namespace = KerbalKonstructs
        name = AdvancedTextures

        // Optional
        newShader = null;         // name of the shader which should be used

        transforms = "Any";       // on which meshes the changes should be made, default is everywhere
        _MainTex = null;          // texture
        _BumpMap = null;          // normal map
        _ParallaxMap = null;      // height map
        _Emissive = null;         // legacy shader  U4 name for emissive map
        _EmissionMap = null;      // U5 std shader name for emissive map
        _MetallicGlossMap = null; // U5 metallic (standard shader)
        _OcclusionMap = null;     // ambient occlusion
        _SpecGlossMap = null;     // U5 metallic map (standard shader - spec gloss setup)

        BuiltinIndex = 0         // set this to something higher, if there is more than one texture with the same name.
    }
