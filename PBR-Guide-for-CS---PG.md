# Glossary:

*   CS = Community Shaders
*   PG = ParallaxGen aka PG Patcher

# Material Standards

## Transparency

### Nif/Mesh Object

*   BSTriShape (child of NiNode)
    *   Extended Translucency (CS Feature)
        *   To enable geometry to enable support for this feature, you must:
        *   Add a NiIntegerExtraData node as a child of BSTriShape.
            *   In NifSkope:
                *   Add 1 to \[Num Extra Data List] of BSTriShape.
                *   Refresh \[Extra Data List], and expand it.
                *   Click the + for the next open Extra Data item slot, and select NiIntegerExtraData.
                *   Select the NiIntegerExtraData node, and in the Name->\[Value] field, right-click and select "Edit String Index".
                *   Type in "AnisotropicAlphaMaterial" and press "Ok".
                *   Integer Data->\[Value] - Enter "3". This is the value used for Anisotropic shading defined by the Feature.
*   NiAlphaProperty (child of BSTriShape)
    *   \[ ] Enable Blending - This flag removes shadow casting from the object, which is usually unwanted, though could be used sometimes.
    *   \[x] Enable Testing - This allows pixel of a certain transparency not to render, which enables the albedo map to control holes, etc.
    *   Alpha Test Function: \[Greater] - This means all pixels above \[Alpha Test Threshold] will be rendered.
    *   Alpha Test Threshold: \[128] - Can be tweaked per use case, but 128 means pixels under 50% opacity will be invisible.
    *   \[ ] No Sorter - Disables sorting of pixels, not necessary for most cases.
*   BSLightingShaderProperty (child of BSTriShape)
    *   Shader Type -> \[Value] = "Default"
    *   Shader Flags 1 -> \[Value]:
        *   \[x] Specular
        *   \[x] Receive\_Shadows
        *   \[x] Cast\_Shadows
        *   \[x] Own\_Emit
        *   \[x] Remappable\_Textures
        *   \[x] ZBuffer\_Test
    *   Shader Flags 2 -> \[Value]:
        *   \[x] ZBuffer\_Write
    *   Alpha -> \[Value] = "0.95" - Can be tweaked per use case. This is the main transparency modifier for the BSTriShape. If using Extended Translucency Anisotropic Shading, 0.95 is a decent value for fabrics to show some light without looking plastic.

### PG Patcher JSON file

*   In the mod folder, create a json file: \[mod\_name]/PBRNifPatcher/\[your\_json\_name].json
*   "subsurface": true
*   "subsurface\_opacity": 0.15 - Can tweak per use case. When using the albedo as the '\[texture]\_s' map, higher values appear to make the fabric facing away from the light become darker, while lower values make it appear as a light version of the albedo.
*   "fuzz": {
    *   "texture": true, - Requires a '\[texture]\_f' DDS texture (can use a copy of albedo).
    *   "weight": 1.5 - Can tweak per use case. If '\[texture]\_f' is a copy of the albedo, higher value makes the specular color resemble the albedo color more than the default white.
        }
