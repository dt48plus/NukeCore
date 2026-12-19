# Cleanly

**A denoiser for Nuke.** Cleanly removes the noise from CG renders and camera footage. It keeps edges, fine
textures and thin geometry intact.

![A 32 spp render on the left, the same frame through Cleanly on the right](images/hero.png)

`v1.0.0` · Nuke 16.0 and later (tested on 16.0 and 17.1) · Windows 10/11 · NVIDIA GPU (CUDA), or CPU · free · by **Ilhan Turan**
([ilhanturan.fr](https://ilhanturan.fr))

---

## Two engines

| Engine | Made for | Built on |
|---|---|---|
| **Core** | CG renders: beauty and light passes | [Intel Open Image Denoise](https://www.openimagedenoise.org/) 2.5.1 |
| **Spectral** | Camera footage, and renders without albedo or normal passes | Cleanly's own denoiser, not based on OIDN |

**Core** gives OIDN clean guides first: it denoises the albedo and normal passes before using them. It then runs
OIDN on up to 8 flipped and rotated copies of the frame and averages them. It also finds the grain left by
gaussian pixel filters (Arnold, V-Ray), which OIDN alone does not remove.

**Spectral** is a fast denoiser of its own, made for the grain of real cameras.

Core is the default engine of a new node.

## Results

Four Cycles scenes, 640×360, 8 frames each, rendered at 32 samples and compared with the same frames at 4096
samples. PSNR in dB on the tonemapped image, average of the 8 frames. Higher is better.

| Cleanly setting | Detail | Depth of field | Fog | Interior | **Average** |
|---|---|---|---|---|---|
| Noisy input (32 spp) | 42.83 | 41.06 | 39.89 | 29.77 | 38.39 |
| Core, temporal, albedo + normals + motion vectors | 54.62 | 53.15 | 54.53 | 43.63 | **51.48** |
| Core, albedo + normals | 54.63 | 53.00 | 54.26 | 43.52 | 51.35 |
| Core, beauty only | 50.41 | 51.07 | 54.19 | 42.89 | 49.64 |
| Spectral, beauty only | 44.95 | 46.59 | 47.90 | 37.72 | 44.29 |

On CG renders, use Core with albedo and normal AOVs. Temporal adds little to the score on these scenes, but it
steadies the result over time.

**Detail:** fine textures and thin geometry.
![Detail: noisy, Cleanly, reference](images/compare_detail.png)

**Fog:** volumetric light (shown 1.5 stops brighter).
![Fog: noisy, Cleanly, reference](images/compare_fog.png)

**Interior:** caustics through glass, soft shadows.
![Interior: noisy, Cleanly, reference](images/compare_interior.png)

## Features

- **Temporal:** steadies the result over time, along your motion vectors or, without them, by optical flow.
- **Light layers:** cleans up to 10 light passes or AOVs with the beauty. Layers that add up to the beauty still add
  up to it after cleaning.
- **Frames:** clean the whole sequence, a range, or a single frame.
- **Fireflies:** pulls isolated very bright pixels down.
- **Grain kept and sharpening:** give back some grain, or sharpen, per detail size.
- **Analyze:** measures the noise of the input and suggests settings.
- **Views:** the result, the removed noise, the fireflies matte, the guides, the temporal mask, a noise map.

Every knob has a tooltip.

## Install

1. Download `Cleanly-v1.0.0.zip` from the [release](../../../../releases/tag/Cleanly-v1.0.0) and unzip it. It holds
   a `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside that `.nuke` folder into your own `.nuke` folder (Windows:
   `C:\Users\<you>\.nuke`). Say yes if Windows asks to merge the folders.
3. Open `init.py` in your `.nuke` folder (create it if it does not exist) and add these lines. The first one is
   needed only once, for all your dt48plus nodes:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   nuke.pluginAddPath('./gizmos/dt48plus/Cleanly')
   ```
4. Restart Nuke. Cleanly is in the dt48plus menu of the Nodes toolbar, or press Tab and type `Cleanly`.

```
.nuke/gizmos/dt48plus/
  menu.py                  the dt48plus menu of the Nodes toolbar
  dt48plus.png             its icon
  LICENSE.md               the licence
  Cleanly/
    Cleanly.gizmo          the node
    cleanly_gizmo.pyc      builds the node's inputs and layers
    knobs.json             the node's knobs
    menu.py                hides the engine's own entry from the Nodes menu
    Cleanly.png            the node's icon
    Cleanly.ofx.bundle/    the engine, with the OIDN runtime and its licences
```

**Best results on CG:** render albedo and normal AOVs, and motion vectors for temporal.

## Licence

Free for personal, student and commercial work. Decompiling, disassembling or reverse engineering Cleanly, by hand
or with AI tools, is not allowed. Full terms: [dt48plus Freeware Licence](../../LICENSE.md).
Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Credits

Cleanly by **Ilhan Turan** · [ilhanturan.fr](https://ilhanturan.fr) · dt48plus.
Core is built on Intel Open Image Denoise, © Intel Corporation, Apache License 2.0.
