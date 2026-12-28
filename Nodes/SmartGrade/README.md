# SmartGrade

**Colour matching for Nuke.** Plug the shot you want to fix in **src** and the look you want in **ref**, press **Analyze**: SmartGrade solves nine ways to match them at once. Switching between them is instant, and nothing is computed when the script loads or renders.

![One CG shot (src) matched to four references: sunset, forest, overcast city, night, with the Tone Match mode](images/hero.png)

`v1.2.0` · Nuke 16.0 and later · tested on Nuke 16.0 and 17.1, Windows · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download SmartGrade v1.2.0](../../../../releases/tag/SmartGrade-v1.2.0)** · [also on Nukepedia](https://www.nukepedia.com/tools/gizmos/colour/smartgrade/)

---

## Modes

| Mode | What it matches |
|---|---|
| **Reinhard** | Mean and spread of each channel. |
| **Lift/Gain** | The dark half and the bright half of each image; safe on HDR plates. |
| **White Balance** | The colour cast of ref; src keeps its exposure. |
| **Reinhard Lab** | Mean and spread in the l-alpha-beta colour space of Reinhard (2001). |
| **Covariance** | Mean and the full colour covariance. |
| **MKL** | Mean and full covariance with the smallest colour change (Monge-Kantorovitch). |
| **Percentile** | The 1st and 99th percentiles of each channel. |
| **Histogram** | The whole distribution of each channel, as a curve. |
| **Tone Match** | The light of ref tone by tone, from the shadows to the highlights, with its exposure and contrast, then each colour of src pulled towards the close colours of ref; src keeps its shading. |

![The same match with the nine modes](images/modes.png)

## Features

- **Colour Only:** the colours of the grade with the luminance of src.
- **Frames:** pick the frame of src and one or more frames of ref (`1001`, `1001 1050 1100`, `1001-1100x10`).
- **Only a Part:** compare a box of each image only, the skin or the sky for example. See below.
- **Moving Plate:** **Analyze Range** solves every frame of a range against the same ref, smooths it over time and
  keys it, so the grade follows a plate whose light changes.
- **(Un)premult:** set for you by Analyze when src is premultiplied.
- **Bake:** writes the grade of the current mode as native Nuke nodes after src (Grade, ColorMatrix, Expression),
  keyed after Analyze Range. Scripts then render without SmartGrade.
- **Mask:** mask, invert, fringe and mix, as on Nuke's own nodes.

## Comparing only a part

1. Set **Src Area** or **Ref Area** to **box**: the viewer shows that image with a box in its middle. Drag its edges.
2. Or faster: **Ctrl+Shift+drag** the zone in the viewer, then press **From Viewer**: the box takes that region.
3. **Analyze** puts the viewer back where it was.

**View** shows src or ref again with its box, **Reset** puts the box back in the middle. Key the box to follow something
that moves: Analyze Range reads each frame in its own box.

## Values below 0

Reinhard, Lift/Gain, Covariance, MKL, Percentile and Histogram shift the values, so the darkest pixels of src can end
below 0; Reinhard Lab can too, slightly, on very saturated colours. They are kept, as Nuke's own nodes do: add a Clamp
after the node if your comp needs none.

## Inputs

| Input | |
|---|---|
| **src** | The shot to grade. |
| **ref** | The look to match. |
| **mask** | Optional. Where the grade applies. |

Every knob has a tooltip, and the **?** of the panel explains every mode.

![The SmartGrade panel](images/panel.png)

*The panel of an earlier version: since 1.2.0, View and From Viewer sit next to Src Area and Ref Area.*

## Install

1. Download `SmartGrade-v1.2.0.zip` from the [release](../../../../releases/tag/SmartGrade-v1.2.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus node only: open `init.py` in your `.nuke` folder (create it if it does not exist) and add
   this line:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `SmartGrade`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** copy the new files over the old ones. **Uninstall:** delete `gizmos/dt48plus/SmartGrade.gizmo`.

Scripts that use the node open on any machine that has it installed.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Decompiling it or redistributing it is not allowed: link to this page instead.

## Credits

Reinhard: E. Reinhard, M. Ashikhmin, B. Gooch, P. Shirley, *Color Transfer between Images*, 2001. MKL: F. Pitié and A. Kokaram, *The linear Monge-Kantorovitch linear colour mapping for example-based colour transfer*, 2007.
