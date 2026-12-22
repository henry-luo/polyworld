<h1 align="center">PolyWorld</h1>

<p align="center"><b>An open library of procedural 3D models of the living world.<br>Grown from code, checked against nature, free to use.</b></p>

<p align="center">
  <a href="https://henry-luo.github.io/polyplant/#japanese-maple"><img src="docs/images/japanese-maple.webp" width="96" alt="Japanese maple" title="Japanese maple · PolyPlant"></a>
  <a href="https://henry-luo.github.io/polyplant/#jacaranda"><img src="docs/images/jacaranda.webp" width="96" alt="Jacaranda" title="Jacaranda · PolyPlant"></a>
  <a href="https://henry-luo.github.io/polyflora/#rose"><img src="docs/images/rose.webp" width="96" alt="Garden rose" title="Garden rose · PolyFlora"></a>
  <a href="https://henry-luo.github.io/polyflora/#queen-agave"><img src="docs/images/queen-agave.webp" width="96" alt="Queen Victoria agave" title="Queen Victoria agave · PolyFlora"></a>
  <a href="https://henry-luo.github.io/polyaqua/#aqua-sea/flame-angel"><img src="docs/images/flame-angel.webp" width="96" alt="Flame angelfish" title="Flame angelfish · PolyAqua"></a>
  <a href="https://henry-luo.github.io/polyaqua/#habitat/acropora"><img src="docs/images/acropora.webp" width="96" alt="Blue-tipped Acropora coral" title="Blue-tipped Acropora · PolyAqua"></a>
  <a href="https://henry-luo.github.io/polyanimal/#monarch"><img src="docs/images/monarch.webp" width="96" alt="Monarch butterfly" title="Monarch · PolyAnimal"></a>
  <a href="https://henry-luo.github.io/polyanimal/#veiled-chameleon"><img src="docs/images/veiled-chameleon.webp" width="96" alt="Veiled chameleon" title="Veiled chameleon · PolyAnimal"></a>
</p>

<p align="center"><sub>Maple · Jacaranda · Rose · Agave · Angelfish · Acropora · Monarch · Chameleon<br>Click any model to open it in 3D.</sub></p>

<p align="center">
  <b>4,934</b> models&nbsp;&nbsp;·&nbsp;&nbsp;<b>1,515</b> coming&nbsp;&nbsp;·&nbsp;&nbsp;<b>3,877</b> wiki pages&nbsp;&nbsp;·&nbsp;&nbsp;<b>1,770</b> animated&nbsp;&nbsp;·&nbsp;&nbsp;<b>3</b> levels of detail&nbsp;&nbsp;·&nbsp;&nbsp;<b>MIT</b> licensed
</p>

PolyWorld aims to become the largest open-source library of procedural 3D models. Every model should be **photorealistic**, **physically and biologically accurate**, **modular**, **highly configurable**, **animated** wherever its subject moves, and **rich in metadata**, down to a wiki page with a photograph of the real thing. Everything is plain files and plain code, so people and AI agents can find, read, change and reuse the models with equal ease.

Open a viewer in your browser. There is nothing to install.

**[PolyPlant](https://henry-luo.github.io/polyplant/)** · **[PolyFlora](https://henry-luo.github.io/polyflora/)** · **[PolyAqua](https://henry-luo.github.io/polyaqua/)** · **[PolyAnimal](https://henry-luo.github.io/polyanimal/)**

## What makes PolyWorld different

| Principle | In practice |
|---|---|
| **Photorealistic** | Physically based glTF materials with base color, normal, occlusion, roughness and metalness. Each PolyPlant specimen paints its own bark and leaf textures from one seeded noise field, so the wood and the foliage agree. |
| **True to life** | Botanical families and real life stages: bud, bloom, fruit and wither for flowers; egg, larva, pupa and adult for insects; tadpole to adult for frogs. Leaves, flowers and fruit are fitted triangle by triangle so they never pass through each other. |
| **Modular** | The generators share botany modules for organs, patches and brushes. Flora's flowers and fruit mount on Plant's trees and shrubs, and gardens and landscapes plant both together. |
| **Highly configurable** | Every procedural model is a recipe. Change the seed, height, branching, leaf shape, bloom size, bark, cultivar tint and more, then share the result as a link or as JSON. |
| **Animated** | Fish swim and glide, axolotls crawl, butterflies walk and hover, orbweavers weave and bullfrogs swim. Switching the level of detail keeps the pose and the clock. |
| **Rich in metadata** | English and scientific names, plus Chinese names for flowers. Family, order, habitat, size and diet. Credits and licenses for every model. Triangle counts, texture memory and a SHA-256 digest for every published GLB. |
| **Human and AI friendly** | Stable IDs, plain JSON catalogs, recipe JSON, wiki sources in Markdown and ES modules that run in the browser and in Node. No build step and no account. |

## Projects

| Project | Subjects | Models | Wiki pages | Explore |
|---|---|---:|---:|---|
| [PolyPlant](https://github.com/henry-luo/polyplant) | Trees, shrubs, grasses, ferns, crops, climbers, mosses and other plants | 1,549 | 1,549 | [Demo](https://henry-luo.github.io/polyplant/) · [Wiki](https://henry-luo.github.io/polyplant/docs/wiki/) · [Landscapes](https://henry-luo.github.io/polyplant/landscapes.html) |
| [PolyFlora](https://github.com/henry-luo/polyflora) | Flowers, succulents, cacti, orchids, wildflowers, mushrooms, cones and nuts | 1,206 | 1,095 | [Demo](https://henry-luo.github.io/polyflora/) · [Wiki](https://henry-luo.github.io/polyflora/doc/wiki/) · [Gardens](https://henry-luo.github.io/polyflora/garden.html) |
| [PolyAqua](https://github.com/henry-luo/polyaqua) | Fish, corals, invertebrates, marine mammals, water plants and aquarium scenery | 626 | 626 | [Viewer](https://henry-luo.github.io/polyaqua/) · [Wiki](https://henry-luo.github.io/polyaqua/docs/wiki/) |
| [PolyAnimal](https://github.com/henry-luo/polyanimal) | Insects, arachnids, molluscs, reptiles, amphibians, myriapods and crustaceans, with their life stages | 1,553 | 607 | [Viewer](https://henry-luo.github.io/polyanimal/) · [Wiki](https://henry-luo.github.io/polyanimal/wiki/) |
| **Total** | | **4,934** | **3,877** | |

### PolyPlant

Grow palms, conifers, eucalypts, herbs, mosses and aquatic plants in your browser. Pick a preset, edit its recipe, orbit the result and export it as glTF.

- PolyPlant now includes **all 1,549 presets** across [20 plant types](https://github.com/henry-luo/polyplant#the-plant-library). There are 773 trees, 298 shrubs, 139 grasses, 120 crops, 24 ferns, 19 climbers and 176 presets across 14 other types.
- The **54 Kitchen Garden crops** grow flowers, fruit, pods and storage roots.
- **SeedThree** adds Athel Tamarisk, Common Lime, London Plane, Walnut and the forked shrub Blackbrush. These five use stored bark and foliage maps. TreeGen paints its surfaces as it grows.
- **Four levels:** L0 Full, L1 Game, L2 Mobile and an L3 billboard captured from L0.
- **Three landscapes** to explore in 3D: a tropical lagoon, lakeside wildflowers and an autumn trail.
- The **species wiki** has 1,549 pages with live models. Of those, 983 have species notes and 971 have reference photos.

### PolyFlora

Procedural flowers, cut stems, succulents, cacti, garden plants, wildflowers, orchids and other epiphytes, and mushrooms. Leaves, flowers, buds and fruit are fitted so that no two organs intersect.

- **1,095 presets in 137 botanical families**, plus **111 cones and nuts**: 47 conifer cones and 64 nuts and acorns, twelve of which open in cutaway.
- **Floraison** adds 12 editable flowers and clusters. Change individual whorls, colors and the branching pattern.
- **Life stages:** on whole plants, switch between Bud, Bloom, Fruit and Wither. The plant regrows from the same seed.
- **Cut flowers** come as a single stem, a bunch or a dried bunch. Cultivar tints recolor petals and bracts.
- **Plant-hosted species:** 26 presets, among them cherry, magnolia, hydrangea and king protea, grow Flora's flowers and fruit on a whole plant from Plant.
- **Three garden demos** planted from 26 bedding forms: a fence border, a driveway island and a rose walk.
- **Species wiki** with a page for every preset, 1,066 of them with a reference photo. Search in English, Chinese or Latin.

### PolyAqua

626 aquatic models, ready to view, animate and download as GLB.

- **437 fish:** 190 freshwater and 256 saltwater, with nine species in both groups. Also 45 invertebrates, 37 water plants, 33 corals and sponges, 12 marine mammals, 41 rocks and pieces of wood, amphibians, a reptile, and aquarium equipment, substrate and decorations.
- **Animated:** 571 models move in the viewer, and 446 of them have a second motion, such as Glide alongside Swim. 488 animals export as an animated GLB.
- **Three levels:** L0 Full, L1 Game and L2 Mobile. The catalog records triangles, file size, texture memory and SHA-256 for each.
- **Wiki** with a page for every entry: an article, a facts table, a reference photo, a three-view sheet and the live model.

### PolyAnimal

607 animals in 3D, many of them through their whole life cycle.

- **Groups:** 332 insects, 100 molluscs, 70 reptiles, 60 arachnids, 30 amphibians, 14 myriapods and 1 crustacean.
- **1,553 distinct models:** 607 adults, 6 additional ant workers and 940 developmental stages. Follow a monarch from egg to butterfly or a bullfrog from tadpole to adult.
- **1,199 animated models** with embedded clips such as Walk, Hover, Swim and Weave.
- **Three levels:** L0 Full, L1 Game and L2 Mobile, with embedded materials and animation clips.
- **Wiki** with a page for every animal: life-cycle notes, a reference photo, three views of each stage and the live model.

## Model design

PolyWorld is one project, developed in [Lambda Script](https://github.com/henry-luo/lambda), that releases several libraries. Its generators share code, data and standards. PolyPlant and PolyFlora port their generators module by module to plain JavaScript, so every model still grows in your browser. PolyAqua and PolyAnimal publish the finished models as GLB files with full metadata.

```mermaid
flowchart LR
    G["PolyWorld generators<br>in Lambda Script"] --> C[("One shared<br>catalog")]
    G --> Q["QA: parity, renders,<br>photo review"]
    Q --> P["PolyPlant · PolyFlora<br>ported generators"]
    Q --> A["PolyAqua · PolyAnimal<br>published GLBs"]
    C --> P
    C --> A
    P --> U["GLB at L0 · L1 · L2<br>recipe and catalog JSON<br>species wiki"]
    A --> U
```

### One catalog

Every PolyWorld model has one entry in a shared catalog, keyed by `project:id`, with its English and scientific names, family, kind and source. The four public libraries list **4,934 models** covering **4,906 distinct entries** in the shared catalog. The difference comes from 26 PolyFlora presets that share entries with their PolyPlant hosts and two pairs of PolyAqua models that share entries for the blue mussel and great scallop.

Of the **6,421 catalog entries**, **1,515** remain outside the standalone libraries. Some already appear in demos, including PolyFlora’s bedding plants and PolyPlant’s Lakeside hiker.

| Outside the standalone libraries | Catalog entries |
|---|---:|
| PolyInterior designs | 600 |
| PolyGarden decorations and garden specimens | 290 |
| Rocks, gems, landforms and ground cover | 185 |
| More aquatic life: river mammals, new marine species and 88 life stages | 161 |
| Vehicles and street infrastructure | 150 |
| Legacy plants (51), bedding forms (26), ground presets (9), Flora variants (2) and the Lakeside hiker (1) | 89 |
| Birds and mammals for PolyAnimal | 40 |
| **Total** | **1,515** |

- **One subject, one entry.** A tulip that both Plant and Flora can grow resolves to one entry through aliases. Seeds, placements and levels of detail add no rows.
- **Parts and variants stay linked.** An acorn is its own model, and it points back to its oak with `part_of`. An alternative geometry names its original with `variant_of`.
- **Search before you build.** Before starting a model, contributors search by scientific and common name, review possible duplicates and reserve the ID, so no subject is modeled twice by accident.
- **Every release ships its slice** as a plain JSON catalog with stable IDs, names, credits and per-level files.

### Plant and Flora grow together

Plant grows the whole plant: trunk, branches, bark, foliage, roots, grasses and fronds. Flora grows the organs that make a species recognizable: flowers, buds, fruit, seed heads, cones and nuts. Both build on the same botany modules.

- **Flora on Plant.** Flora fits its flowers to the flower positions of a Plant tree or shrub and replaces them, keeping the original wherever a flower would collide. This is how the cherry, almond, magnolia, lilac and protea grow.
- **Plant with Flora.** Plant's Kitchen Garden crops use Flora's organs for their flowers, fruit, pods and storage roots.
- **Everywhere together.** The PolyPlant landscapes and PolyFlora gardens plant both side by side, and PolyAqua's water lilies come from Plant's waterline species.

### One standard for every model

| Area | Standard |
|---|---|
| **Levels of detail** | **L0 Full** for close inspection, **L1 Game** for real-time scenes and **L2 Mobile** for phones and distant views. Vegetation adds an **L3 Billboard**. Every level keeps the distinctive silhouette. |
| **Level switching** | Rigs are shared across levels, so the camera, life stage, pose and animation time carry over when the level changes. |
| **File names** | `<namespace>/<slug>.lod<level>.glb`. The stable ID `<namespace>/<slug>` names the same model at every level and across rebuilds. |
| **Units and axes** | Meters, right-handed, Y up, with consistent forward axes and placement pivots. A few large PolyAqua species use aquarium display scale. |
| **Costs** | Triangles, stored bytes, texture memory and a SHA-256 digest for every level, checked against budgets. In PolyAqua, L1 stays under 16,500 triangles and L2 under 7,500. |
| **Format** | glTF 2.0 with PBR materials. Repeated organs and coral polyps use `EXT_mesh_gpu_instancing`. PolyPlant and PolyFlora also export a baked GLB for tools that lack it. |
| **Provenance** | English and scientific names, source, license, credit and reference photographs for each model. |

### Use the models

Download a GLB from any viewer, read a project's JSON catalog, or grow a model in code. The same modules run in the browser and in Node 22 or later.

```js
import * as plant from './src/plant.js';            // in a PolyPlant checkout

const oak = plant.generate(plant.recipe(0, { seed: 7, height: 14 }));
for (const group of oak.groups) console.log(group.kind, group.mesh.indices.length / 3);
```

## Model QA and testing

A model ships after two kinds of review: automatic checks that measure it, and a visual comparison with the real organism or object.

| Check | What it proves | Projects |
|---|---|---|
| **Parity with the source** | Each JavaScript port grows the same meshes, poses and painted textures as the Lambda Script original. Fitted Flora models match to within 2e-9, Plant-hosted plants to within 3e-10 and the Kitchen Garden to within 3e-11. | PolyPlant, PolyFlora |
| **Grow every preset** | Every preset is grown end to end, with checks on every mesh, index and instance matrix, and on PolyPlant's painted maps. Level tests verify the L0, L1 and L2 geometry. | PolyPlant, PolyFlora |
| **Collision-free organs** | The organ fitter returns exactly what the native fitter returns. Multithreaded fitting stays bit-identical to single-threaded fitting, confirmed by a fingerprint of every model. | PolyFlora |
| **File integrity** | Every GLB has the expected byte count, SHA-256 digest, triangle count, texture size, animation list and credit, and the file inventory matches the catalog exactly. | PolyAqua, PolyAnimal |
| **glTF validation** | The Khronos glTF Validator checks every published GLB. | PolyAqua, PolyAnimal |
| **Render and motion** | Every model is rendered headless at L0, L1 and L2. A blank render, or an animation that does not move, fails. The same run saves front, side and three-quarter views. | PolyAqua, PolyAnimal |
| **Viewer and wiki** | Headless browser tests exercise search, sharing, downloads and level switching. PolyAqua and PolyAnimal also test phone layouts and the published sites. The wiki check lists any entry without an article or photo. | All |

**Tests alone cannot approve a model.** A review of sixty models in the [insect-world](https://github.com/xr843/insect-world) project found ten that were visibly wrong although their tests passed. PolyWorld therefore also reviews each model by eye:

1. Choose reference photographs before adjusting the model, and record their source, author and license.
2. Compare front, side, three-quarter and top views at all three levels with the photographs: silhouette, proportions, colors and surface detail.
3. Watch each animation at normal speed, and switch L0 → L1 → L2 and back in a live scene to check that nothing jumps.
4. Turn each defect into a regression test that fails on the old model before repairing it.
5. Keep the last accepted renders until the replacement passes review.

## Coming soon

### PolyGarden

Design 3D gardens and walk through them. Plant PolyPlant and PolyFlora species in beds spaced by their mature size, lay out rock gardens with river, scree and cliff brushes, and decorate them from nearly 300 garden pieces: pots and vases, baskets, stands, figurines, wind spinners, bonsai pots and bronze pots, each with its own finishes.

**TODO** — bring over 18 [Vegetation](https://github.com/yomotsu/vegetation/tree/aade61cb2eec00aa8297df683ebe2cd10d085504) presets with their palettes, wind weights, colliders and three levels of detail. These are included in the 51 legacy plants above.

| Group | Presets |
|---|---|
| Trees (6) | Broadleaf, Pine, Fir, Willow, Bamboo, Bamboo Shoot |
| Plants (2) | Bush, Grass |
| Flowers (7) | Allium, Daisy, Tulip, Poppy, Bluebell, Calla, Primrose |
| Crops (3) | Cabbage, Pumpkin, Carrot |

### PolyInterior

600 interior designs from around the world and across history, among them a Chinese wedding cabinet, a Japanese andon, a Korean bandaji, an Ethiopian coffee service, a Mexican molcajete, a Greek krater, a Georgian tallboy, a Victorian Chesterfield, an Art Deco clock, a horn gramophone and a complete modern office. Each comes with three levels of detail, alternative finishes and a real-world size.

### PolyStudio

The integrated offline model editor for all of PolyWorld, developed in Lambda Script. One native app to search the catalog, grow and edit any model, compare its levels of detail, review it against reference photographs and export it, without a browser or a network connection.

Star or watch this repository to hear when they are released.

## Credits

PolyWorld is created by Henry Luo and developed in [Lambda Script](https://github.com/henry-luo/lambda). The web viewers use [three.js](https://threejs.org). PolyWorld also builds on the work of these projects and people.

| Source | Used for | License |
|---|---|---|
| [ProcThreeTree (TreeGen Studio)](https://github.com/SamG-Coder/ProcThreeTree) by SamG-Coder and contributors | Plant's generation routes, species catalog and rule tables; shared botany brushes; shell, reef and tideline forms | MIT |
| [SeedThree](https://github.com/SkyeShark/SeedThree) by SkyeShark | Ground textures of the PolyFlora gardens | MIT |
| [Aquaria](https://github.com/nispa/Aquaria) and its contributors | Aquarium terrain, props and object adapters | MIT; CC0 objects |
| [Nachat's Aquarium gallery](https://cda-social.github.io/aquarium/models-gallery.html) | Fish, plants, driftwood, sand and stones | CC0 |
| [World Fish GLB](https://huggingface.co/datasets/codepawl/world-fish-glb) by codepawl, after the Fish Kit method by [nachat_dayo](https://x.com/nachat_dayo) | 97 fish | CC0 |
| [Kelp](https://github.com/mrdoob/codevember-2026/tree/6c8166d0ecca815413b4aeb857cd03fd7ec90fe0/17) by mrdoob | Kelp forest fish, giant kelp and seafloor algae | MIT |
| [Rock Lab](https://github.com/smithmw7/rock-lab), [three-pinata](https://github.com/dgreenheck/three-pinata) and [Poly Haven](https://polyhaven.com) | Rock forms and tidepool stone maps | MIT; CC0 |
| [Sea Turtle](https://sketchfab.com/3d-models/sea-turtle-23dcb315dea44f5082b020b04710bd31) by [Eloi](https://sketchfab.com/Eloiart) | PolyAqua's green sea turtle | CC BY 4.0 |
| [Insectoids](https://github.com/danielgruginski/Insectoids) by danielgruginski | Insect segmentation, wasp anatomy and wing profiles | CC0 |
| [Insect World](https://github.com/xr843/insect-world) by xr843 | Catalog keys for 53 insect studies, and the model review method | MIT |
| [Insect egg database](https://doi.org/10.1038/s41597-019-0049-y) by Church, Donoughe, de Medeiros and Extavour (2019) | Egg dimensions | Research data |
| [Antscan](https://github.com/henry-luo/polyanimal/blob/main/NOTICE.md#antscan) by Katzke, Hita Garcia, Lösel and colleagues (2025) | Nine ant workers and adults | CC BY 4.0 |
| Natural History Museum, London, via [GBIF](https://www.gbif.org), and iNaturalist photographers | Butterfly and moth wing textures | CC BY 4.0; CC0 |
| [Wikimedia Commons](https://commons.wikimedia.org) photographers | Reference photos in the wikis, linked and credited on each page | Each photo's own |

The monarch preview above uses a wing photograph © The Trustees of the Natural History Museum, London ([BMNHE_1084121_53282](https://www.gbif.org/occurrence/1291182366)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), cropped, mirrored and color corrected. Each project's notice lists the exact sources, changes and per-model credits: [PolyPlant](https://github.com/henry-luo/polyplant/blob/main/NOTICE.md) · [PolyFlora](https://github.com/henry-luo/polyflora/blob/main/NOTICE.md) · [PolyAqua](https://github.com/henry-luo/polyaqua/blob/main/NOTICE.md) · [PolyAnimal](https://github.com/henry-luo/polyanimal/blob/main/NOTICE.md).

## License

Each project's original code, models and wiki text are released under the MIT license. Third-party assets keep their own licenses, as listed in each project's notice.
