# Glossary: 
* CS = Community Shaders
* PG = ParallaxGen aka PG Patcher

# Material Standards
## Transparency
### Nif/Mesh Object
* NiAlphaProperty
* * [ ] Enable Blending - This flag removes shadow casting from the object, which is usually unwanted, though could be used sometimes.
* * [x] Enable Testing - This allows pixel of a certain transparency not to render, which enables the albedo map to control holes, etc.
* * Alpha Test Function: [Greater] - This means all pixels above [Alpha Test Threshold] will be rendered.
* * Alpha Test Threshold: [128] - Can be tweaked per use case, but 128 means pixels under 50% opacity will be invisible.
* * [ ] No Sorter - Disables sorting of pixels, not necessary for most cases.