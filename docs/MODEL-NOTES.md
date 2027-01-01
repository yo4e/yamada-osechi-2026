# Model notes | Yamada Family Osechi 2027

[Back to the project](../README.md)

Final model, completed January 1, 2027. The details below document the photo-based reconstruction, including inferred geometry and material approximations. They are not a recipe or a claim of exact measured dimensions.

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
