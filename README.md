# Yamada Family Osechi 2027

Three black lacquer boxes, opened side by side for the Japanese New Year. This 3D model preserves how the Yamada family arranged the dishes, down to the bamboo picks across the fish cakes and the snow peas laid over the lotus root.

**[Explore in 3D](https://yo4e.github.io/yamada-osechi-2027/)** · **[Download the GLB (23.4 MB)](https://github.com/yo4e/yamada-osechi-2027/raw/refs/heads/main/yamada-osechi-2027.glb)** · [View from above](overhead.jpg)

[![An angled render of three open black boxes with gold fans, pink and white fish cakes, rolled egg, and carved vegetables](preview.jpg)](https://yo4e.github.io/yamada-osechi-2027/)

The three reference photographs and the short video were captured on **January 1, 2027**.

## Explore the boxes

Drag to orbit, scroll or pinch to zoom, and right-drag to pan. Choose **Angled** or **Top** to reset the camera. The numbered buttons bring each box into focus.

| Box | What to look for |
| --- | --- |
| 1 · Celebration dishes | Alternating pink and white fish cakes, kelp rolls, chestnuts, black beans, chrysanthemum-cut turnip, sesame burdock and small candied fish |
| 2 · Sliced dishes | Herring roe, overlapping ham slices, light braised meat, a browned roll and a row of rolled egg with a plum pick |
| 3 · Simmered dishes | Pierced slices of lotus root, shiitake, taro, twisted konnyaku, flower-cut carrots and eight snow peas |

Dish names describe what the food looks like. Some identifications and the number of hidden pieces are estimates.

## Use the model

1. Download [yamada-osechi-2027.glb](https://github.com/yo4e/yamada-osechi-2027/raw/refs/heads/main/yamada-osechi-2027.glb). The file includes all geometry, materials and textures.
2. In Blender, choose **File → Import → glTF 2.0** and select the GLB. Switch to **Material Preview** or **Rendered** to see the textures. Other glTF 2.0 viewers can open the same file.
3. Expand the three top-level nodes in the Outliner. Move a whole box, a dish group or an individual mesh. Keep the UVs and vertex colors when exporting to another format.

The glTF scene uses meters with Y up. The decorated fronts face positive Z. Each shell is about 19.1 cm square and 5.1 cm tall. The full arrangement spans about 58.0 × 19.1 cm and reaches 6.5 cm at its highest point. **The scale is estimated.** There were no measured dimensions.

The GLB contains 272 meshes, 623,480 triangles, 38 materials and 37 embedded JPEG textures. It uses standard glTF features and needs no external decoder. The preview images are renders of this file.

To run the viewer from a local copy of this repository, start `python3 -m http.server 8000 --bind 127.0.0.1` in the repository folder and open [localhost:8000](http://localhost:8000/). The page loads [model-viewer](https://modelviewer.dev/) 4.1.0 from jsDelivr. The GLB itself works offline.

## How it was reconstructed

The three overhead photographs were aligned to the square trays. The video follows the boxes and dips toward the front. It shows how the food overlaps, but too little of each surface appears from multiple directions for a complete photogrammetric scan. The model was built by fitting contours, cross sections and heights to those views. An earlier pass used 30 video frames to study the roe and fish. For the first box, six more close views helped distinguish the sheen of the steamed fish cakes from the pale cut tips of the turnip.

For the latest revision, 24 additional video frames helped identify the overlapping slices next to the roe, the way light breaks across the kelp, and the depth of the simmered vegetables.

The shells, rounded rims, feet and two compartment inserts are modeled separately. The gold fans were redrawn from the video. Isolated areas of the photographs supply the food colors and textures. Small-scale surface detail comes from a mix of geometry and normal maps.

### Surface detail in Box 1

The red and white **kamaboko** are 27 separate slices. Bands of color from the original photograph and an earlier texture follow the curved skin of each slice. Exposed sections of the same color stand in for the areas hidden by the pick. The cut faces have a finer grain than the skin. The interior of the paste and the depth of the pink layer are inferred.

**Kikka-kabu** is turnip cut to resemble a chrysanthemum. The tips brighten toward their edges, with warmer tones in the deeper cuts. Color, surface normals and roughness approximate the way light spreads in the flesh. The material is opaque and uses no simulated subsurface scattering. The inside walls of the cuts were adjusted by at most 0.57 mm at the estimated scale. The overall dimensions and placement of the pieces stayed the same.

The yuzu peel has a pitted outer surface and pale pith. Fibers follow the gourd ties around the kelp rolls. The syrup on the chestnuts reflects light more diffusely than the glaze on the beans.

### Three details to explore

- **Kombu-maki, Box 1.** Look to the left of the fish cakes, behind the chestnuts. The gourd ties press into the rolled kelp. Slight changes in the exposed edges, a ridge where each leaf overlaps and fine creases break up the reflection. Local variations in brightness from four small areas of kelp informed the surface texture. The seams and exact course of the fibers are inferred.
- **Ham, Box 2.** Seven slices fan out beside the herring roe. Five have browned rims around bands of fat and pink meat. Their estimated central thicknesses range from about 6.5 to 8.1 mm. The two paler slices at the back are about 5 mm thick in the model. Their precise cut is uncertain. The ends have their own texture coordinates so the grain follows the rounded edges. The lighter braised meat and the browned roll in the middle row are separate dishes.
- **Nishime, Box 3.** Taro and lotus root sit closer to the back wall. Broad folds of konnyaku overlap on the left, with braised pieces extending under the carrots on the right. Eight new pieces model the partially hidden lower layer. These comprise two portions of taro, one lotus-root slice, three pieces of braised meat and two carrot slices. Their names include `inferred` in the scene. The count and shapes of these pieces are estimates. The box and the arrangement of the eight snow peas are unchanged.

### Reading the layers

- **Herring roe, Box 2.** Four prominent pieces have distinct curved profiles. At the estimated scale, each is about 15–19 mm thick at its thickest point. The long upper piece tapers toward the right, and a split interrupts the narrow left end of the front piece. Three more pieces support the stack underneath. The hidden pieces are inferred. A fine normal map describes the eggs, with individual raised grains along the exposed ridges.
- **Candied fish, Box 1.** Each fish has its own curved body, head, fins and forked tail. The two clearest fish in the front row provided the skin patterns. Their modeled bodies are about 4.5 mm thick. The model contains 13 fish in the upper courses and 24 inferred fish below, with 49 modeled sesame seeds. The actual number of fish and seeds is unknown.
- **Sliced and rolled foods.** The fish cakes have arched cross sections. The rolls have rounded skins and separate cut ends. Smaller slices follow the curves and folds of the light braise.
- **Small dishes, Box 1.** Separate glossy beans nestle together beside the fish cakes. The chestnuts have flat peeled facets, and the kelp rolls have spiral ends and knotted ties. The scored turnip opens under two curls of yuzu peel and hollow chili rings. The burdock sticks have cut ends and raised sesame seeds.
- **Simmered dishes, Box 3.** Each lotus-root slice has nine through-holes. The exposed slices measure about 9–10 mm thick at the estimated scale. The positions of covered holes and the layers beneath the visible slices are inferred. The carrots have six carved petals, and the snow peas have raised seeds. The konnyaku strips twist through slits. The taro has faceted sides, and the shiitake caps have curled rims, gills and two prominent cross cuts.

The back walls, undersides, hidden portions, exact counts and food thicknesses are estimates. The decorative pattern repeats around the boxes. Some pieces intersect where they are packed together. The textures retain some photographic highlights and shadows. The closest match is from above and from the front. This visual reconstruction is intended for 3D scenes and has not been prepared for manufacturing or 3D printing.

## License and source material

The [MIT License](LICENSE) covers the GLB, including its geometry, materials and embedded textures, as well as the rendered previews, original viewer code and documentation in this repository. You may adapt and redistribute them, including commercially. Keep the copyright and license notice with copies or substantial portions.

The original photographs, video and audio are private and are not distributed or licensed here. The viewer library is loaded separately under its [own license](https://github.com/google/model-viewer/blob/master/LICENSE).
