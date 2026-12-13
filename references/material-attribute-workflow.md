# Material Attribute Workflow

Use this at the start of every product 3D task. Begin with the exact product information available, then research its materials before selecting a production route or making an asset.

## Identify the material and its visible cues

Match the supplied model number or SKU, specification, photos, and samples to the visible parts. Check exact-product and supplier documents for each part’s material, construction, finish, scale, and optical response. Record a source or a stated uncertainty for every relevant cue. For an original product without a SKU, start from the user’s design or specifications and use references for the intended material and finish.

- Product specifications, approved swatches, supplier documents, and calibrated photographs support claims about the actual product.
- Technical handbooks, standards, and primary research support typical behavior for the material class. Class information alone leaves the specimen's color, gloss, roughness, dimensions, and texture scale unverified.
- Mark texture scale and shader values without sample evidence as demonstration assumptions, even after visual approval.

| Property | Observable cue | Representation | Verification |
| --- | --- | --- | --- |
| Construction, thickness, seam, or edge | Silhouette, visible opening, layer, or cast shadow | Geometry or a validated displacement/trim layer | Side and oblique views |
| Local relief, grain, wear, or variation | Small features respond to light and stay attached while orbiting | Height, normal, or roughness maps and equivalent procedural fields | Same-scale macro and grazing-light views |
| Polish, coat, metallic response, translucency, or directionality | Highlight, transmission, or scattering changes with angle | Material model and controlled lighting, with masks for spatial variation | Same surface from multiple angles |
| Pigment, print, or branding | Stable color and artwork placement | Base color or independent decal UVs | Front, back, edges, and material swaps |

Start with representative render or browser frames to choose the representation. Use maps for spatial variation, a shader and controlled lighting for angular effects, and geometry where the visible volume or silhouette matters.

## Build a comparable test

- Preserve approved geometry and artwork unless the task covers those changes. Use an artwork mask when dense print and substrate need distinct reflectance or relief.
- Tie texture scale and orientation to the product when known. Give artwork and microstructure independent sampling where the renderer supports it. Verify the selected version and shader behavior before adopting a UV workaround.
- Match camera, framing, lighting, exposure, and output handling across variants. For effects other than pigment, use a common-base-color pass where helpful.
- Capture a full product view, close-up, and oblique or grazing-light view. Check an orbit for highlight motion, aliasing in dark folds, seam distortion, and print bleed. Adjust the inspection light to reveal the optical behavior if the first view gives weak evidence.
- Verify a live 3D deliverable on the actual model in the browser. Use still renders as comparison evidence or a fallback. If matching an approved sample across renders or devices, also apply the [color parity contract](color-parity-contract.md).

## Cotton jersey example

Use single jersey as a documented construction assumption when the actual structure is unconfirmed.

| Variant | Evidence-based cue | Demonstration treatment |
| --- | --- | --- |
| Combed cotton | Combing removes short fibers. Similar combed yarns tend to be more uniform and smoother. | Regular fine stitch columns and restrained relief. |
| Washed slub cotton | Slubs are short thick sections of yarn. Washing behavior depends on the finish. | Irregular changes in yarn width or height along courses. Preserve short slubs while filtering fine stitch detail at oblique views. |
| Mercerized cotton | Mercerization under tension increases luster. | Keep the knit visible and use dielectric specular response for a soft moving highlight. Add directionality when warranted. Use cloth sheen for surface-fiber scattering. |

Sources: [Cotton Incorporated Textile Yarns](https://cottonworks.com/wp-content/uploads/2017/11/Textile_Yarns.pdf#page=11), [knitted slub yarn study](https://doi.org/10.35530/IT.076.01.202452), [Cotton Incorporated Dyeing Booklet](https://cottonworks.com/wp-content/uploads/2018/01/Dyeing_Booklet.pdf#page=18), and [Khronos sheen model](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_sheen).
