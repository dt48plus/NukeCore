# AutoTree

**Builds the comp tree of a CG render in Nuke.** Select the Read of a multi-layer EXR, pick light groups, materials or
both, press Build. The tree gives the beauty back exactly, and every pass is there for you to grade.

![The tree of the material passes, with its Utility branch](images/tree_materials.png)

*Diagram drawn from the nodes and positions AutoTree makes, here for an Arnold render.*

`v1.1.0` · Nuke 16.0 and later · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download AutoTree v1.1.0](../../../../releases/tag/AutoTree-v1.1.0)**

---

## Use it

1. Select the Read, the Stamp or the Group that holds the passes. For any other node, tick **Force Selected Node**.
2. Menu bar: **dt48plus_sh > AutoTree**
3. **Mode:** what to build. **Passes:** what goes in. Then **Build**.

One undo (Ctrl+Z) takes the whole tree back. To start from a folder of EXR files, one per pass, hold **Ctrl** when you
launch AutoTree, or use the folder button of the Source step.

![The window: mode, passes, utility passes](images/window.png)

## What it builds

- **Lights:** the light groups, added up.
- **Materials:** a box per category (diffuse, specular, transmission, SSS, coat, sheen, volume, emission). With an
  albedo, the lighting and the colour are apart: you can change one without the other.
- **Both:** the light groups and the materials, one after the other. A change on the first side reaches the second.
  You choose which comes first, and whether they sit one under the other or side by side.
- **Advanced:** the light groups inside each material, or the materials inside each light group. When the render does
  not have those passes, AutoTree estimates them: their sum is exact, how they split it is an estimate.

| Lights | Both, side by side |
|---|---|
| ![The tree of the light groups](images/tree_lights.png) | ![Light groups and materials side by side](images/tree_both.png) |

## What comes with the tree

- **Remainder:** what the beauty holds beyond the passes you picked. It keeps the tree equal to the beauty, even when a
  pass is missing.
- **Utility branch:** depth, normals, position, motion, AO, and a Cryptomatte node per kind, in a box on the right of
  the tree. The passes AutoTree knows are ticked in the **Utility** tab; you can add others or leave some out.
- **Output switch + Solo + Diff** (an option): a menu on one node shows the beauty, the tree, the difference between the
  two x 100, the Remainder, or one light group, category or pass alone. Put it back on the tree before a render.
- **Unpremult and Premult:** the passes are read unpremultiplied and the result is premultiplied again. A glow or a volume
  seen where the alpha is 0 stays in the picture.
- **Empty passes** are left out: the ones that are black on the current frame.
- **Backdrops** are see-through: a frame and a label, with your nodes behind. Tick **Fill Backdrops** for a filled one.
- **OUTPUT:** the last node, the place for your Write.

Everything is made of native Nuke nodes: a script with the tree opens on a machine without AutoTree.

## Renderers

AutoTree finds the renderer from the names of the passes: **Arnold, V-Ray, Karma, Octane, Redshift, RenderMan,
Cycles / Eevee**, or generic names. If a pass is not where you want it, **Advanced mapping** moves it, and AutoTree
remembers it for that renderer.

Light groups whose names say nothing are found in the pixels: the layers that, added up, give the beauty.

## Good to know

- Tested in Nuke 16.0 and 17.1, on Windows, with real Arnold and Blender renders. The other renderers follow the pass
  names and the formulas of their documentation.
- A file without an rgba layer, as Blender writes them, is read by its Combined or Beauty layer.
- "Empty" is read on the current frame: go to a frame where the lights are on, or untick **Skip empty passes**.
- The window has its own look. **Settings > Customize** takes it all the way to Nuke's own style.
- Your settings are kept in `.nuke/dt48_ui.json`, the colours and mappings in `AutoTree/AutoTreeUserSettings.json`.

## Install

1. Download `AutoTree-v1.1.0.zip` from the [release](../../../../releases/tag/AutoTree-v1.1.0) and unzip it.
2. Copy the `dt48plus_sh` folder of its `.nuke` folder into your own `.nuke` folder.
3. First dt48plus shelf tool only: add `nuke.pluginAddPath('./dt48plus_sh')` to `.nuke/init.py`.
4. Restart Nuke.

Details on the [Shelf](../README.md#install) page.

## Credits

The layouts of **Both** and **Advanced** follow the methods shown in the *CG Compositing Series* of
[Compositing Mentor](https://compositingmentor.com/category/cg-compositing-series/). AutoTree is a separate tool,
written from scratch, and is not made or endorsed by them.
