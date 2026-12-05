The third and fourth texture are optional extra layers on the ground of a static, painted by the **blend mask**. They are available in the grass shader (module `GrassColor2`) and in the terrain shader (module `KKTerrain`, which KK uses in place of `GrassColor2` and `GrasColor`).

## Blend mask channels

| Mask channel | Layer |
|---|---|
| black | the ground: grass (grass shader) or the planet's terrain (terrain shader) |
| red | the tarmac texture |
| green | the third texture |
| blue | the fourth texture |

The layers are blended over each other in this order: **ground → tarmac → third → fourth**. Where channels overlap, the later layer ends up on top. Mixed or darker mask colors blend by their intensity.

## Settings

The same settings exist for the third (`Third…`) and the fourth (`Fourth…`) texture.

| Model config (MODULE) | Instance config | Meaning |
|---|---|---|
| `DefaultThirdTexture` | `ThirdTexture` | The texture. `BUILTIN:/` names work (see [Builtin Textures](https://github.com/GER-Space/Kerbal-Konstructs/wiki/Builtin-Textures-for-KSP-1.8)). Empty: no layer. |
| `DefaultThirdTextureColor` | `ThirdTextureColor` | RGB tints the texture, **alpha is the layer's strength**. The default `0,0,0,0` turns the layer off; `1,1,1,1` shows the texture as it is. |
| `DefaultThirdTextureTiling` | `ThirdTextureTiling` | The texture's scale (repeats per meter). |
| `DefaultThirdTextureTileRandom` | `ThirdTextureTileRandom` | Random tiling to hide repeats (grass shader only, see below). |
| `DefaultThirdTextureGray` | `ThirdTextureGrayScale` | Makes the texture gray before the tint, so the color alone sets its hue. |

The layer covers a pixel by **mask channel × color alpha × texture alpha**. Where the third or fourth texture covers the ground, the ground's brightness boost and the terrain's specular are not applied.

The texture picker in the grass editor offers the [Texture Presets](https://github.com/GER-Space/Kerbal-Konstructs/wiki/Texture-Presets), the stock KSC textures and every texture a model sets in its `GrassColor2` / `KKTerrain` module. Any other texture can be used by typing its path.

## Grass shader and terrain shader

| | Grass shader (`GrassColor2`) | Terrain shader (`KKTerrain`) |
|---|---|---|
| Mapping | Box mapping in the static's own frame: one projection, chosen by the dominant axis of the surface | In the planet's frame, blended over three projections like the planet's terrain |
| Rotating the static | The texture rotates with it | The texture stays aligned to the planet |
| Neighbouring statics | Each static has its own pattern | The pattern is fixed to the planet, so it continues across neighbouring statics |
| Random tiling | Works | Not supported: the setting is ignored |

## Notes

- Both shaders have normal map slots for the third and fourth texture, but KK doesn't set them yet: the layers are always flat.
- A texture with an alpha channel can cut out parts of the layer (the texture alpha multiplies the strength).

## Example

    MODULE
    {
        namespace = KerbalKonstructs
        name = GrassColor2
        GrassMeshName = Ground

        DefaultBlendMaskTexture = MyMod/Textures/myPad_mask    // red: concrete, green: gravel, blue: markings
        DefaultTarmacTexture = BUILTIN:/ksc_exterior_terrain_asphalt

        DefaultThirdTexture = MyMod/Textures/gravel
        DefaultThirdTextureColor = 1,1,1,1      // full strength, no tint
        DefaultThirdTextureTiling = 0.5

        DefaultFourthTexture = BUILTIN:/white8x8
        DefaultFourthTextureColor = 1,0.8,0,1   // yellow markings
        DefaultFourthTextureTiling = 1
    }
