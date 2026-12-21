# Cleanly

**A denoiser for Nuke.** Cleanly removes the noise from CG renders and restores camera and video footage. It keeps
edges, fine textures and thin geometry intact.

![A 32 spp render on the left, the same frame through Cleanly on the right](images/hero.png)

`v1.0.0` · Nuke 16.0 and later · Windows 10/11 · NVIDIA GPU (CUDA), or CPU · free · by **Ilhan Turan**
([ilhanturan.fr](https://ilhanturan.fr))

---

## Two engines

| Engine | Made for | Built on |
|---|---|---|
| **Core** | CG renders: beauty and light passes | [Intel Open Image Denoise](https://www.openimagedenoise.org/) 2.5.1 |
| **Spectral** | Camera and video footage, and renders without albedo or normal passes | Cleanly's own denoiser, not based on OIDN |

**Core** gives OIDN clean guides first: it denoises the albedo and normal passes before using them. It then runs
OIDN on up to 8 flipped and rotated copies of the frame and averages them. It also finds the grain left by
gaussian pixel filters (Arnold, V-Ray), which OIDN alone does not remove.

**Spectral** measures the noise of the footage by brightness and by detail size, then cleans each frame with the
frames around it.

Core is the default engine of a new node.

## Results

Four CG scenes, 640×360, 8 frames each, rendered at 32 samples and compared with the same frames at 4096
samples. PSNR in dB on the tonemapped image, average of the 8 frames. Higher is better.

| Cleanly setting | Detail | Depth of field | Fog | Interior | **Average** |
|---|---|---|---|---|---|
| Noisy input (32 spp) | 42.82 | 41.06 | 39.89 | 29.77 | 38.39 |
| Core, temporal, albedo + normals + motion vectors | 54.62 | 53.15 | 54.53 | 43.63 | **51.48** |
| Core, albedo + normals | 54.63 | 53.00 | 54.26 | 43.52 | 51.35 |
| Core, beauty only | 50.41 | 51.07 | 54.19 | 42.89 | 49.64 |
| Spectral, beauty only | 44.95 | 46.59 | 47.90 | 37.71 | 44.29 |

On CG renders, use Core with albedo and normal AOVs. Temporal adds little to the score on these scenes, but it
steadies the result over time.

**Detail:** fine textures and thin geometry.
![Detail: noisy, Cleanly, reference](images/compare_detail.png)

**Fog:** volumetric light (shown 1.5 stops brighter).
![Fog: noisy, Cleanly, reference](images/compare_fog.png)

**Interior:** caustics through glass, soft shadows.
![Interior: noisy, Cleanly, reference](images/compare_interior.png)

## Camera and video footage

Tick **restore camera footage** (Cleanup tab), or press **Auto camera**, for display RGB footage with no guides or
motion vectors: phone and camera clips, scans, tapes.

- **Noise profile:** measured per frame, or built once from a flat region you draw in the Viewer, or locked.
- **Short temporal window:** up to 5 frames each side, used only where they agree with the frame, so moving objects
  stay sharp; very fast motion, like a mouth opening, can lag slightly behind. A cut to another shot is detected,
  so the frames of the other shot are left out.
- **Tape and old footage:** steadies the jitter of video lines, reduces frame and local flicker, repairs dust and
  scratches from both sides of the frame, and reduces periodic interference.
- **Colour:** reduces colour speckles and blotches, and keeps the colour detail that the nearby frames confirm.
- **Presets** for common footage (heavy flicker, repeated frames, strong noise, high ISO, underwater, shadows, old
  film and more), and profiles you can save and load as JSON.

**Test on real footage.** Three live-action shots from *Tears of Steel*, 640×360 crops of the 1920×800 release, not
scaled, with simulated camera sensor noise added (light-dependent, slightly correlated, new noise every frame). Each
result is compared with the clean frame. PSNR in dB, average of 8 frames in the middle of a 16-frame render. Flicker is the
frame-to-frame change of the error on flat areas: lower is steadier.

| Shot | Noisy | Core | Spectral | **Spectral + Auto camera** | Flicker, noisy / Auto camera |
|---|---|---|---|---|---|
| Canal, two actors | 23.57 | 26.16 | 29.80 | **30.96** | 47.1 / 6.3 |
| Faces, fast head move | 23.02 | 24.42 | 29.04 | **31.46** | 65.3 / 5.7 |
| Close-up, mechanical arm | 25.16 | 29.16 | 32.33 | **33.61** | 30.6 / 5.2 |

Use Spectral with **Auto camera** on footage: Core is made for CG renders.

![Footage: noisy, Cleanly with Auto camera, clean frame](images/compare_camera_canal.png)

![Footage close-up: noisy, Cleanly with Auto camera, clean frame](images/compare_camera_close.png)

*Tears of Steel* footage (CC) Blender Foundation | [mango.blender.org](https://mango.blender.org), CC BY 3.0.
The noise is ours; the clean frames are the film as released.

### Generic mode

For footage where only part of the brightness range can be measured, such as a dark shot with one plain wall.
Draw a flat region in the Viewer (at least 32 × 32 pixels) and press **Build profile**. Cleanly measures the noise
in each of the eight brightness ranges that the region covers. It fills the other ranges from a typical noise
curve of the family you pick: **sensor** (digital cameras and phones), **TV** (video and tape) or **film**.
The measured ranges always win, and the filled ones are only a starting point you can adjust by hand.
**adapt to footage** lets the profile follow the stable areas of each frame, and **protect detail** keeps fine
luminance detail in its short temporal window. The presets *Generic sensor*, *Generic TV* and *Generic film* set
it all up in one click.

## Features

- **Temporal:** steadies the result over time, along your motion vectors or, without them, by optical flow.
- **Light layers:** cleans up to 10 light passes or AOVs with the beauty. Layers that add up to the beauty still add
  up to it after cleaning.
- **Frames:** clean the whole sequence, a range, or a single frame.
- **Fireflies:** pulls isolated very bright pixels down, and can repair isolated dark pixels.
- **Grain kept and sharpening:** give back some grain, or sharpen, per detail size, without halos.
- **Analyze:** measures the noise of the input and suggests settings.
- **Views:** compare the input with the result, and see the removed noise, the defects found and the light
  correction.

Every knob has a tooltip.

## Knobs

| Tab | What you set there |
|---|---|
| **Cleanly** | Denoise or fireflies only, engine, input space (scene linear or display), denoise strength (0 to 4), mix. Advanced: quality, refine (1, 2, 4 or 8 passes), luminance and chrominance mix, frames to clean. Analyze, filter noise, smooth flat areas, view. |
| **Temporal** | Temporal on or off, radius, keep detail. With motion vectors: strength. Without: noise level, steady light. For footage: optical flow, temporal cleanup, colour detail, near duplicates, frame flicker, local flicker, dust and scratches. |
| **Cleanup** | Camera restoration, Auto camera, noise profile and its region, noise level. Advanced: presets, saved profiles, the eight brightness ranges of the noise curve, residual luma, colour blotches, broad noise, fine grain, interference. |
| **Detail** | Sharpening of fine, medium and large detail, with over-sharpening prevention. Grain given back per detail size, luma and chroma. |
| **Inputs** | Beauty layer, albedo, normal and motion vector layers, guides, denoise alpha, light layers to clean, device, GPU and cache budgets. |

## Install

1. Download `Cleanly-v1.0.0.zip` and unzip it. It holds a `README.txt` and a `.nuke` folder.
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
  menu.py                    the dt48plus menu of the Nodes toolbar
  dt48plus.png               its icon
  LICENSE.md                 the licence
  Cleanly/
    Cleanly.gizmo            the node
    cleanly_gizmo.py         builds the node's inputs, layers and camera tools
    cleanly_regions.py       suggests a flat region for the noise profile
    cleanly_profile_stats.py measures the noise in that region
    knobs.json               the node's knobs
    menu.py                  hides the engine's own entry from the Nodes menu
    Cleanly.png              the node's icon
    Cleanly.ofx.bundle/      the engine, with the OIDN runtime and its licences
```

**Best results on CG:** render albedo and normal AOVs, and motion vectors for temporal.

## Licence

Free for personal, student and commercial work. Decompiling, disassembling or reverse engineering Cleanly, by hand
or with AI tools, is not allowed. Full terms: [dt48plus Freeware Licence](../../LICENSE.md).
Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Credits

Cleanly by **Ilhan Turan** · [ilhanturan.fr](https://ilhanturan.fr) · dt48plus.
Core is built on Intel Open Image Denoise, © Intel Corporation, Apache License 2.0.
