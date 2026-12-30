# TurbulentDisplace

**Fractal distortion for Nuke.** Bends the image with animated noise: turbulence, bulges, twists and waves.

![The demo scene, then the Turbulent and Twist displacements](images/hero.png)

`v1.0.0` · Nuke 16.0 and later · tested on Nuke 16.0 and 17.1, Windows · GPU (BlinkScript) or CPU · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download TurbulentDisplace v1.0.0](../../../../releases/tag/TurbulentDisplace-v1.0.0)** · [also on Nukepedia](https://www.nukepedia.com/tools/gizmos/transform/turbulentdisplace/)

**This is the rewritten 1.0.0** (30 December 2026): a new engine with its own look. A script made with an earlier download opens with the same settings and renders a different picture: keep the old file for shots in progress.

---

## What it does

- **Displacement:** Turbulent, Bulge, Twist and their Smoother forms, Vertical, Horizontal and Cross displacement.
- **Amount** and **Size** of the distortion, **Offset (Turbulence)**, **Complexity**.
- **Evolution:** animate the distortion with **Evolution**, loop it with **Cycle Evolution**, change it with
  **Random Seed**.
- **Pinning:** keep the edges of the image in place: all of them, one axis or one side. **Resize Layer** lets the distortion spread past
  the frame.
- **Antialiasing for Best Quality:** Low or High.
- **Mask:** plug a matte in the **mask** input to distort only there.

## Inputs

| Input | |
|---|---|
| **src** | The image to distort. |
| **mask** | Optional. Where the effect applies. |

The output is premultiplied rgba. Every knob has a tooltip.

![The TurbulentDisplace panel](images/panel.png)

## Install

1. Download `TurbulentDisplace-v1.0.0.zip` from the [release](../../../../releases/tag/TurbulentDisplace-v1.0.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus node only: open `init.py` in your `.nuke` folder (create it if it does not exist) and add
   this line:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `TurbulentDisplace`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** copy the new files over the old ones. **Uninstall:** delete `gizmos/dt48plus/TurbulentDisplace.gizmo`.

Scripts that use the node open on any machine that has it installed.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Decompiling it or redistributing it is not allowed: link to this page instead.
