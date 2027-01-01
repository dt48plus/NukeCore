<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo_dark.svg">
    <img src="images/logo_light.svg" alt="Cleanly" width="440">
  </picture>
</p>

<p align="center">
  <b>A denoiser for Nuke.</b> Cleanly takes the noise out of CG renders and out of camera footage.<br>
  It keeps edges, fine texture and thin lines, and the picture stays steady from one frame to the next.
</p>

<p align="center">
  <b><a href="../../../../releases/tag/Cleanly-v1.2.0">Download v1.2.0</a></b> ·
  <a href="https://www.ilhanturan.fr/nuke/cleanly">Website</a> ·
  <a href="https://www.nukepedia.com/tools/plugins/filter/cleanly/">Nukepedia</a> ·
  <a href="wiki/README.md">Wiki</a> ·
  <a href="#install">Install</a>
</p>

![A noisy render on the left of the line, the same frame cleaned by Cleanly on the right](images/hero.png)

<p align="center">
  Nuke 16 and 17 · tested on Nuke 16.0 and 17.1, Windows 11 · NVIDIA GPU (CUDA), or CPU · free<br>
  by <b>Ilhan Turan</b> (<a href="https://ilhanturan.fr">ilhanturan.fr</a>)
</p>

---

## Two engines

One node, two engines. The **source** menu at the top of the panel picks one.

| source | Made for | What to plug in |
|---|---|---|
| **Core (CG render, OIDN 3.0 alpha)** | CG renders and their light layers. A new node starts on it. | The render. Add albedo, normals and motion vectors when you have them. |
| **Spectral (camera)** | Anything filmed: cameras, phones, tape, film. | The footage, nothing else. |

How each one works: [the wiki](wiki/README.md#two-engines).

## Results

Four CG scenes rendered at 32 samples: 38.50 dB on average as rendered, **54.52 dB** after Core with albedo, normals and
motion vectors. Higher is closer to the finished render. Every figure and how it was measured: [Results](wiki/Results.md).

**Footage:** a dark training simulator, lit by its screens (shown 2 stops brighter), and a young eagle with its wings
open (shown 1 stop brighter).
![Camera footage: as shot, and cleaned by Cleanly](images/compare_camera.png)

## Quick start

**A render**

1. Put Cleanly right after the Read, before any resize or blur. Leave **source** on *Core*.
2. Albedo, normals and motion vectors in the same EXR are found by their names. If they are in another EXR, plug it
   in **utility**. The **Inputs** tab says what was found.
3. Set **view** to *before / after* to judge, then back to *result*.

**A plate**

1. Put Cleanly right after the Read, before any grade, resize or retime.
2. Set **source** to *Spectral (camera)*. Leave **input space** on *scene linear (render)* if Nuke linearized the
   plate when it read it, which is the usual case.
3. Judge it in motion, not on one frame.

**A large comp**

Do not put Cleanly at the end of one. It reads several frames to clean one, and Nuke has to work them all out.

1. Render what is above to EXR first, and put Cleanly on the Read of that render.
2. Render after Cleanly too, and go on from that second render: the rest of the comp then no longer waits for it.

If Cleanly has to stay inside the comp and a frame takes very long, Nuke may lack room for its cache. By default the
cache takes 50 % of the memory of the computer. Nuke empties it by itself, the oldest pictures first, so a comp that needs
more has the same nodes worked out again and again. If the computer has memory to spare, raise it in the preferences of Nuke:
`Preferences > Performance > Caching > comp cache size (%)`. Leave some memory for the other programs.

The result is not right? See [what to change](wiki/Quick-start.md).

## Wiki

| Page | What is in it |
|---|---|
| [**Quick start**](wiki/Quick-start.md) | First steps on a render and on a plate, and what to change when the result is not right. |
| [**Inputs and layers**](wiki/Inputs.md) | What to plug in, and the layer names that are found. |
| [**Settings**](wiki/Settings.md) | Every setting of the five tabs, with its default. |
| [**Results**](wiki/Results.md) | Measures on CG renders, and pictures. |
| [**Limits**](wiki/Limits.md) | What Cleanly does not do. |

## Install

1. Download `Cleanly-v1.2.0.zip` from the [release](../../../../releases/tag/Cleanly-v1.2.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes if
   Windows asks to merge the folders.
3. Open `init.py` in your `.nuke` folder (create it if it does not exist) and add these lines. The first one is
   needed only once, for all your dt48plus nodes:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   nuke.pluginAddPath('./gizmos/dt48plus/Cleanly')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `Cleanly`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

```
.nuke/gizmos/dt48plus/
  menu.py                    the dt48plus menu of the Nodes toolbar
  dt48plus.png               its icon
  LICENSE.md                 the licence
  Cleanly/
    Cleanly.gizmo            the node
    Cleanly.ofx.bundle/      the engine, with the icon, the licence of OIDN and what Cleanly is built with
    init.py                  its entry in the Nodes menu, and help for projects made with an older Cleanly
```

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** close Nuke, delete `gizmos/dt48plus/Cleanly/`, then copy the new one. Remove any other copy of `Cleanly.ofx.bundle`. **Uninstall:** delete that folder and its
line in `init.py`.

Scripts that use the node open on any machine that has it installed. A script made with an older Cleanly opens too, and its
node takes the new engine by itself. Its settings are kept. Those that the new version no longer has are left out.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Credits

- Cleanly by **Ilhan Turan** · [ilhanturan.fr](https://ilhanturan.fr) · dt48plus.
- Core is built on Open Image Denoise 3.0 alpha: © Intel Corporation, Apache License 2.0.
- Spectral also uses a small neural network of our own. It was trained on frames of *Tears of Steel* with simulated
  noise: (CC) Blender Foundation | [mango.blender.org](https://mango.blender.org),
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- Camera footage on this page: NASA, images.nasa.gov
