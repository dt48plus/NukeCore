# Cleanly

**A denoiser for Nuke.** Cleanly removes the noise from CG renders and camera footage. It keeps edges, fine
textures and thin geometry intact.

![A 32 spp render on the left, the same frame through Cleanly on the right](images/hero.png)

`v1.0.0` · Nuke 17.0 and later · Windows 10/11 · NVIDIA GPU (CUDA), or CPU · free · by **Ilhan Turan**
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

## Results

Four Cycles scenes rendered at 32 samples, compared with the same frame at 4096 samples. PSNR in dB, tonemapped.
Higher is better. Cleanly Core with its default settings.

| Scene | Noisy (32 spp) | **Cleanly** | Cleanly, temporal |
|---|---|---|---|
| Interior | 29.71 | **43.29** | 43.34 |
| Depth of field | 41.12 | **53.18** | 53.35 |
| Detail | 43.08 | **54.85** | 54.91 |
| Fog | 39.90 | **54.31** | 54.30 |
| **Average** | 38.45 | **51.41** | 51.47 |

**Interior:** caustics through glass, soft shadows.
![Interior crop: noisy, Cleanly, reference](images/compare_interior.png)

**Detail:** fine textures and thin geometry.
![Detail crop: noisy, Cleanly, reference](images/compare_detail.png)

**Fog:** volumetric light (exposure raised to show it).
![Fog crop: noisy, Cleanly, reference](images/compare_fog.png)

## Speed

A 1920×816 production render, 24 frames, RTX 4070 Ti. Time per frame once the sequence is running, reading and
writing the EXR included (reading and writing alone: 0.031 s). The first frame of a sequence takes longer: it
loads the GPU code and, in temporal mode, the frames around it.

| Mode | Time per frame | First frame |
|---|---|---|
| Spectral | **0.061 s** | 0.21 s |
| Spectral, temporal | 0.086 s | 1.21 s |
| Core, temporal | 0.104 s | 1.29 s |
| Core | 0.175 s | 0.35 s |

For instant feedback while you tune a comp, set **refine** to `1x (fast)`, then back to `8x (best)` for the final
render.

## Features

- **Temporal:** steadies the result over time, along your motion vectors or, without them, by optical flow.
- **Light layers:** cleans up to 16 light passes or AOVs with the beauty. Layers that add up to the beauty still add
  up to it after cleaning.
- **Frames:** clean the whole sequence, a range, or a single frame.
- **Fireflies:** pulls isolated very bright pixels down.
- **Grain kept and sharpening:** give back some grain, or sharpen, per detail size.
- **Analyze:** measures the noise of the input and suggests settings.
- **Views:** the result, the removed noise, the fireflies matte, the guides, the temporal mask, a noise map.

Every knob has a tooltip.

## Install

1. Download `Cleanly-v1.0.0.zip` from the [Releases](../../../../releases) page and unzip it.
2. Copy the `Cleanly` folder anywhere, for example into `~/.nuke`.
3. Add this line to `~/.nuke/init.py` (create the file if it does not exist), with your own path:
   ```python
   nuke.pluginAddPath("C:/Users/you/.nuke/Cleanly")
   ```
4. Restart Nuke. Press Tab and type `Cleanly`.

```
Cleanly/
  Cleanly.gizmo          the node
  cleanly_gizmo.py       builds the node's inputs and layers
  knobs.json             the node's knobs
  menu.py                hides the engine's own entry from the Nodes menu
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
