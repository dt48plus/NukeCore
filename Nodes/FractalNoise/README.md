# FractalNoise

**Animated fractal noise for Nuke.** 17 fractal types and 4 noise types, from soft clouds to cracked rock, strings and swirls, with transform, sub settings, a looping evolution, wind and blending modes.

![Four of the 17 fractal types: Basic, Swirly, Rocky, Strings](images/hero.png)

`v1.1.0` · Nuke 16.0 and later · tested on Nuke 16.0 and 17.1, Windows · GPU (BlinkScript) or CPU · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download FractalNoise v1.1.0](../../../../releases/tag/FractalNoise-v1.1.0)** · [also on Nukepedia](https://www.nukepedia.com/tools/gizmos/draw/fractalnoise/)

---

## What it does

- **Fractal Type:** Basic, Turbulent Smooth, Turbulent Basic, Turbulent Sharp, Dynamic, Dynamic Progressive, Dynamic
  Twist, Max, Smeary, Swirly, Rocky, Cloudy, Terrain, Subscale, Small Bumps, Strings, Threads.
- **Noise Type:** Block, Linear, Soft Linear, Spline. **Invert**, **Contrast**, **Brightness**, **Overflow**.
- **Transform:** Rotation, Scale (uniform or width and height), Offset Turbulence, Perspective Offset, Complexity.
- **Sub Settings:** Sub Influence, Sub Scaling, Sub Rotation, Sub Offset, Center Subscale.
- **Evolution:** animate the noise with **Evolution**, loop it with **Cycle Evolution**, change it with
  **Random Seed**.
- **Wind:** tick **Enable Wind** and the noise moves by itself, no keyframes: the large shapes slowly, the fine details
  faster. **Wind Speed**, **Wind Direction**, and **Wind Loop** for a loop without a jump.
- **Opacity / Blending:** the noise blends over the input with 16 blending modes.
- **Clean at any size:** detail finer than a pixel fades out, so the noise does not flicker when it moves.
- **Mask:** plug a matte in the **mask** input to apply it only there.

![The 17 fractal types, default settings](images/types.png)

![Wind on the Basic and Cloudy types, in a loop](images/wind.webp)

Nothing plugged in: the noise renders at the project format, or at the one you pick with **Format**. Plugged in:
it takes the format of the input and keeps its alpha.

## Inputs

| Input | |
|---|---|
| **src** | Optional. The image the noise renders on and blends over. |
| **mask** | Optional. Where the effect applies. |

The output is premultiplied rgba. Every knob has a tooltip.

![The FractalNoise panel](images/panel.png)

For a noise that sticks to 3D geometry, see [P_FractalNoise](../P_FractalNoise/README.md).

## Install

1. Download `FractalNoise-v1.1.0.zip` from the [release](../../../../releases/tag/FractalNoise-v1.1.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus node only: open `init.py` in your `.nuke` folder (create it if it does not exist) and add
   this line:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `FractalNoise`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** copy the new files over the old ones. **Uninstall:** delete `gizmos/dt48plus/FractalNoise.gizmo`.

Scripts that use the node open on any machine that has it installed.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Decompiling it or redistributing it is not allowed: link to this page instead.
