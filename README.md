# Yamada Family Osechi 2026

Three black lacquer boxes, opened side by side for the Japanese New Year. This 3D model preserves how the Yamada family arranged the dishes, down to the bamboo picks across the fish cakes and the snow peas laid over the lotus root.

**[Explore in 3D](https://yo4e.github.io/yamada-osechi-2026/)** · **[Download the GLB (14.3 MB)](https://github.com/yo4e/yamada-osechi-2026/raw/refs/heads/main/yamada-osechi-2026.glb)** · [View from above](overhead.jpg)

[![An angled render of three open black boxes with gold fans, pink and white fish cakes, rolled egg, and carved vegetables](preview.jpg)](https://yo4e.github.io/yamada-osechi-2026/)

The family chose **2026** for the title. The three reference photographs and the short video were captured on **January 1, 2027**.

## Explore the boxes

Drag to orbit, scroll or pinch to zoom, and right-drag to pan. Choose **Angled** or **Top** to reset the camera. The numbered buttons bring each box into focus.

| Box | What to look for |
| --- | --- |
| 1 · Celebration dishes | Alternating pink and white fish cakes, kelp rolls, chestnuts, black beans, pickled radish, sesame burdock and small candied fish |
| 2 · Sliced dishes | Herring roe, overlapping slices of meat, a browned roll and a row of rolled egg with a plum pick |
| 3 · Simmered dishes | Pierced slices of lotus root, shiitake, taro, twisted konnyaku, flower-cut carrots and eight snow peas |

Dish names describe what the food looks like. Some identifications and the number of hidden pieces are estimates.

## Use the model

1. Download [yamada-osechi-2026.glb](https://github.com/yo4e/yamada-osechi-2026/raw/refs/heads/main/yamada-osechi-2026.glb). The file includes all geometry, materials and textures.
2. In Blender, choose **File → Import → glTF 2.0** and select the GLB. Switch to **Material Preview** or **Rendered** to see the textures. Other glTF 2.0 viewers can open the same file.
3. Expand the three top-level nodes in the Outliner. Move a whole box, a dish group or an individual mesh. Keep the UVs and vertex colors when exporting to another format.

The glTF scene uses meters with Y up. The decorated fronts face positive Z. Each shell is about 19.1 cm square and 5.1 cm tall. The full arrangement spans about 58.0 × 19.1 cm and reaches 6.5 cm at its highest point. **The scale is estimated.** There were no measured dimensions.

The GLB contains 192 meshes, 461,740 triangles, 21 materials and ten embedded JPEG textures. It uses standard glTF features and needs no external decoder. The preview images are renders of this file.

To run the viewer from a local copy of this repository, start `python3 -m http.server 8000 --bind 127.0.0.1` in the repository folder and open [localhost:8000](http://localhost:8000/). The page loads [model-viewer](https://modelviewer.dev/) 4.1.0 from jsDelivr. The GLB itself works offline.

## How it was reconstructed

Each overhead photograph was aligned to a square tray. An initial set of 30 video frames helped establish the layout and relative heights. A second pass used 30 frames selected for views of the cut edges, overlapping pieces and garnishes. The camera moved along the boxes and dipped toward the front. Feature matches covered too little of the same surface from different directions for a reliable full scan.

The shells, rounded rims, feet and two compartment inserts were built as geometry. Food outlines were traced in the aligned views, then given rounded edges, shaped profiles and shallow surface relief. Masked areas of the photographs supply the food textures. The glossy black beans use a separate material, and the gold fan pattern was redrawn from the video.

In Box 3, the exposed edges in the video suggest slices of lotus root about 9–10 mm thick at the estimated scale. Each slice is a separate mesh with nine through-holes. The visible openings follow the photographs. The covered holes and the lower slice beneath the right-hand piece are estimates. The cut faces and inner walls use separate texture regions. Vertex colors shade the inside of the holes and the lower slice to suggest how little light reaches them.

Other details include six-petal cuts in the carrots, a raised seam and seeds on each snow pea, ties around the kelp rolls and cupped petals on the plum picks. The snow peas and picks can be moved independently of the food beneath them.

The back walls, undersides, hidden layers, food thicknesses and parts beneath the garnishes are inferred. The decorative pattern repeats around the boxes. Some pieces overlap, and the textures retain highlights and shadows from the photographs. Expect the closest match from above and from the front. This is a visual reconstruction for reuse in 3D scenes. It has not been prepared for manufacturing or 3D printing.

## License and source material

The [MIT License](LICENSE) covers the GLB, including its geometry, materials and embedded textures, as well as the rendered previews, original viewer code and documentation in this repository. You may adapt and redistribute them, including commercially. Keep the copyright and license notice with copies or substantial portions.

The original photographs, video and audio are private and are not distributed or licensed here. The viewer library is loaded separately under its [own license](https://github.com/google/model-viewer/blob/master/LICENSE).
