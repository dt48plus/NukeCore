# Volumetrics

**Volumetric light rays for Nuke.** The image, or only the part you pick, streams out from a point as rays of light.

![The demo scene, then Volumetrics with its origin on the string of lights](images/hero.png)

`v1.0.0` · Nuke 16.0 and later · tested on Nuke 16.0 and 17.1, Windows · GPU (BlinkScript) or CPU · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download Volumetrics v1.0.0](../../../../releases/tag/Volumetrics-v1.0.0)** · [also on Nukepedia](https://www.nukepedia.com/tools/gizmos/filter/volumetrics/)

**This is the rewritten 1.0.0** (30 December 2026): a new engine with its own look. A script made with an earlier download opens with the same settings and renders a different picture: keep the old file for shots in progress.

---

## What it does

- **Rays:** **origin**, **intensity**, **ray length**, **radius**, **contrast**, **gamma**; **mode** straight or
  smooth.
- **Blend mode:** how the rays go over the image (normal, screen, addition, overlay and more).
- **Light Color:** tint the rays from a low colour to a high colour.
- **Selection:** cast rays only from the pixels within a window of **Lightness**, **Hue** and **Saturation** (start,
  end, climax, soften, offset). The **selection** input picks them from another image.
- **Channel Control** and **Color Bias:** weight the channels, shift the hue, saturation and lightness of the rays.
- **show:** the result, the selected footage, or the selection only, to set it up.
- **Mask:** plug a matte in the **mask** input to apply it only there.

## Inputs

| Input | |
|---|---|
| **src** | The image. |
| **selection** | Optional. The image whose colours pick the ray source; src when unplugged. |
| **mask** | Optional. Where the effect applies. |

The output is premultiplied rgba. Every knob has a tooltip.

![The Volumetrics panel](images/panel.png)

## Install

1. Download `Volumetrics-v1.0.0.zip` from the [release](../../../../releases/tag/Volumetrics-v1.0.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus node only: open `init.py` in your `.nuke` folder (create it if it does not exist) and add
   this line:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `Volumetrics`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** copy the new files over the old ones. **Uninstall:** delete `gizmos/dt48plus/Volumetrics.gizmo`.

Scripts that use the node open on any machine that has it installed.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Decompiling it or redistributing it is not allowed: link to this page instead.
