# P_FractalNoise

**Fractal noise that sticks to your 3D renders.** The noise of [FractalNoise](../FractalNoise/README.md), read in 3D at a position pass (P): it stays on the objects when the camera moves. Use it as a mask to break up a grade, a light pass or fog.

![The same noise seen from two cameras: it stays on the objects](images/hero.png)

`v1.0.0` · Nuke 16.0 and later · tested on Nuke 16.0 and 17.1, Windows · GPU (BlinkScript) or CPU · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download P_FractalNoise v1.0.0](../../../../releases/tag/P_FractalNoise-v1.0.0)** · [also on Nukepedia](https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/)

**This is the rewritten 1.0.0** (30 December 2026): a new engine with its own look. A script made with an earlier download opens with the same settings and renders a different picture: keep the old file for shots in progress.

---

## What it does

- **Position:** reads the position layer of your render (`position_aa` by default, an Arnold P pass). Any world
  position pass works.
- **Noise:** the 17 fractal types, the noise types of FractalNoise in 3D, and cell noises: Worley, Euclidean,
  Manhattan, Chebyshev, Voronoi, Rings, Rays. **Contrast**, **Brightness**, **Overflow**, **Gamma**.
- **Transform:** **Size** of a noise cell in your scene units, per axis; **Center**, typed or picked in the image
  with **Sample Center**; **Seed**; **Blocky** to snap the noise to blocks; **Complexity**. The **Axis** tab moves,
  turns and scales the noise in 3D like an Axis node.
- **Sub Settings** and **Evolution:** as in FractalNoise.
- **Output:** the noise in rgba, or in alpha only with rgb untouched; **Mix**. The other layers pass through.

![The noise as the mask of a Grade, seen from both cameras](images/grade.png)

Detail finer than a pixel fades out: far surfaces do not shimmer.

## Input

| Input | |
|---|---|
| **src** | An image with the position layer. |

Every knob has a tooltip.

![The P_FractalNoise panel](images/panel.png)

## Install

1. Download `P_FractalNoise-v1.0.0.zip` from the [release](../../../../releases/tag/P_FractalNoise-v1.0.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus node only: open `init.py` in your `.nuke` folder (create it if it does not exist) and add
   this line:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `P_FractalNoise`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** copy the new files over the old ones. **Uninstall:** delete `gizmos/dt48plus/P_FractalNoise.gizmo`.

Scripts that use the node open on any machine that has it installed.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Decompiling it or redistributing it is not allowed: link to this page instead.
