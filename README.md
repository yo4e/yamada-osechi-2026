# Yamada Family Osechi 2027

**An open 3D model of a real Japanese New Year's meal.** Three lacquered food boxes, prepared and arranged by the Yamada family on January 1, 2027, reconstructed as an editable glTF scene.

[Explore in 3D](https://yo4e.github.io/yamada-osechi-2027/) · [Download the GLB (23.4 MB)](https://github.com/yo4e/yamada-osechi-2027/raw/refs/heads/main/yamada-osechi-2027.glb) · [Model from above](overhead.jpg) · [Reference photograph](reference/osechi-2027-overhead-photo.jpg)

[![Three black lacquer boxes of Japanese New Year's food, decorated with golden fans](preview.jpg)](https://yo4e.github.io/yamada-osechi-2027/)

The family has also permitted publication of [one original overhead photograph](reference/osechi-2027-overhead-photo.jpg) for comparison with the model. Identifying camera metadata has been omitted; the image pixels are unchanged.

## What is osechi?

*Osechi ryōri* (おせち料理) is the traditional celebratory food enjoyed in Japan at New Year. A colorful assortment of dishes is often packed into stacked lacquered boxes called *jūbako* (重箱). Many of the dishes express wishes for health, prosperity or a good year ahead, and recipes and arrangements vary from family to family.

For example, sweet black soybeans (*kuromame*) express a wish for good health, candied small fish (*tazukuri*) for a plentiful harvest, and lotus root (*renkon*) for a clear view of the future. This is one family's own arrangement, not a universal or prescribed osechi menu.

Further reading: [New Year's O-sechi Cuisine](https://www.gov-online.go.jp/hlj/en/january_2025/january_2025-03.html) (Government of Japan) · [Washoku: Traditional Dietary Cultures of the Japanese](https://www.maff.go.jp/j/shokusan/gaisyoku/pamphlet/pdf/washoku_english.pdf) · [Renkon no nimono](https://www.maff.go.jp/e/policies/market/k_ryouri/search_menu/2011/index.html) (Ministry of Agriculture, Forestry and Fisheries).

## Explore the boxes

Drag to orbit; scroll or pinch to zoom; right-drag to pan. Choose **Angled**, **Top**, or one of the numbered boxes for a closer view.

| Box | Selected dishes |
| --- | --- |
| 1 · Celebration dishes | Pink and white fish cakes (*kamaboko*), kelp rolls (*kombu-maki*), chestnuts, black soybeans, chrysanthemum-cut turnip (*kikka-kabu*), sesame burdock, candied fish (*tazukuri*) |
| 2 · Sliced dishes | Herring roe (*kazunoko*), overlapping ham slices, light braised meat, browned roll, rolled egg |
| 3 · Simmered dishes (*nishime*) | Lotus root, shiitake mushrooms, taro, twisted konnyaku, flower-cut carrots, snow peas |

Some food identifications and hidden portions are inferred from the reference views.

## Use the model

1. Download [yamada-osechi-2027.glb](https://github.com/yo4e/yamada-osechi-2027/raw/refs/heads/main/yamada-osechi-2027.glb). All geometry, materials and textures are embedded.
2. In Blender, choose **File → Import → glTF 2.0**. Use Material Preview or Rendered shading.
3. The three boxes, dish groups and individual meshes can be selected and moved independently. Preserve UVs and vertex colors when converting formats.

The scene uses meters and Y-up. The estimated arrangement is 58.0 × 19.1 cm; each shell is about 19.1 cm square and 5.1 cm tall. No physical dimensions were measured.

| Model | Final version |
| --- | ---: |
| File size | 23.4 MB |
| Meshes | 272 |
| Triangles | 623,480 |
| Materials | 38 |
| Embedded textures | 37 JPEGs |
| Format | glTF 2.0 binary (GLB); no additional decoder |

To run the viewer locally, start `python3 -m http.server 8000 --bind 127.0.0.1` in the repository and open [localhost:8000](http://localhost:8000/). It loads [model-viewer](https://modelviewer.dev/) 4.1.0 from jsDelivr; the GLB itself can be used offline.

## Reconstruction and limitations

The model was built from three photographs and a short video recorded on January 1, 2027, using manually modeled forms, aligned photo details and procedural material work. It is a visual reconstruction, **not a complete photogrammetric scan**. It is designed for viewing and reuse in 3D scenes, not for manufacturing or 3D printing.

The final version refines individual herring roe and candied fish, thin sliced lotus roots, food textures, ham thickness, the layered simmered dishes and the rolled kelp. Hidden surfaces, exact counts, scale, and some intersections are approximate. See the [model notes](docs/MODEL-NOTES.md) for the detailed method and limitations.

## Repository

- `yamada-osechi-2027.glb` — reusable model
- `index.html` — interactive viewer
- `preview.jpg`, `overhead.jpg` — renders of the model
- `reference/osechi-2027-overhead-photo.jpg` — the one approved original reference photograph
- `docs/MODEL-NOTES.md` — detailed reconstruction notes
- `LICENSE` — MIT license

## License

The [MIT License](LICENSE) covers the GLB (geometry, materials and embedded textures), rendered previews, original viewer code and documentation in this repository. You may adapt and redistribute them, including commercially, subject to the license notice requirements.

The one approved reference photograph is included with the family's permission for comparison. The MIT grant above covers the 3D model and its rendered previews, viewer code and documentation, not the original reference photograph. All other original photographs, video and audio remain private and are not distributed or licensed here. The separately loaded viewer library has its [own license](https://github.com/google/model-viewer/blob/master/LICENSE).
