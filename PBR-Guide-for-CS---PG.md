# Glossary: 
* CS = Community Shaders
* PG = ParallaxGen aka PG Patcher

# Material Standards
## Transparency
### Nif/Mesh Object
* BSTriShape (child of NiNode)
  * Extended Translucency (CS Feature)
    * To enable geometry to enable support for this feature, you must:
    * Add a NiIntegerExtraData node as a child of BSTriShape.
      * In NifSkope: 
        * Add 1 to [Num Extra Data List] of BSTriShape.
        * Refresh [Extra Data List], and expand it.
        * Click the + for the next open Extra Data item slot, and select NiIntegerExtraData.
        * Select the NiIntegerExtraData node, and in the Name->[Value] field, right-click and select "Edit String Index".
        * Type in "AnisotropicAlphaMaterial" and press "Ok".
        * Integer Data->[Value] - Enter "3". This is the value used for Anisotropic shading defined by the Feature.
* NiAlphaProperty (child of BSTriShape)
  * [ ] Enable Blending - This flag removes shadow casting from the object, which is usually unwanted, though could be used sometimes.
  * [x] Enable Testing - This allows pixel of a certain transparency not to render, which enables the albedo map to control holes, etc.
  * Alpha Test Function: [Greater] - This means all pixels above [Alpha Test Threshold] will be rendered.
  * Alpha Test Threshold: [128] - Can be tweaked per use case, but 128 means pixels under 50% opacity will be invisible.
  * [ ] No Sorter - Disables sorting of pixels, not necessary for most cases.
* BSLightingShaderProperty (child of BSTriShape)
  * Shader Type -> [Value] = "Default"
  * Shader Flags 1 -> [Value]:
    * [x] Specular
    * [x] Receive_Shadows
    * [x] Cast_Shadows
    * [x] Own_Emit
    * [x] Remappable_Textures
    * [x] ZBuffer_Test
  * Shader Flags 2 -> [Value]:
    * [x] ZBuffer_Write
  * Alpha -> [Value] = "0.95" - Can be tweaked per use case. This is the main transparency modifier for the BSTriShape. If using Extended Translucency Anisotropic Shading, 0.95 is a decent value for fabrics to show some light without looking plastic.


