# Results

[Home](README.md) · [Quick start](Quick-start.md) · [Inputs and layers](Inputs.md) · [Settings](Settings.md) · **Results** · [Limits](Limits.md) · [Cleanly](../README.md)

---

## CG renders

Four CG scenes, 1920×1080, 8 frames each, rendered at 32 samples and compared with the same frames at 4096 samples.
PSNR in dB on the tonemapped image, average of the 8 frames. It says how close a picture is to the reference: higher
is better. **nearby frames** is on *8 frames*, for the best picture, and so are all the pictures of Core on this page.
The other settings are at their defaults: **refine** is on *2x*. A new node starts at *4 frames*, which is faster.

| What is plugged in | Detail | Depth of field | Fog | Interior | **Average** |
|---|---|---|---|---|---|
| Noisy input (32 samples) | 42.96 | 41.24 | 39.95 | 29.85 | 38.50 |
| Core, beauty only | 55.72 | 56.37 | 55.32 | 46.04 | 53.36 |
| Core, albedo + normals | 57.60 | 57.40 | 55.35 | 46.55 | 54.22 |
| Core, albedo + normals + motion vectors | 58.54 | 57.66 | 55.35 | 46.52 | **54.52** |
| Spectral, beauty only | 55.14 | 55.18 | 54.11 | 43.42 | 51.96 |

- Albedo and normals add 0.9 dB on average. Render them if you can.
- Motion vectors add 0.3 dB on average: +0.9 on Detail, +0.3 on Depth of field,
  0 on Fog and 0 on Interior.
- At *4 frames*, where a new node starts, the averages are the same to 0.05 dB. *8 frames* mostly calms what shimmers on a
  very noisy render. *2 frames* gives 54.39 dB with everything plugged in.
- On a render, use Core even when the beauty is all you have. Spectral is there for footage.

The three pictures below show one frame of the same scenes at 640×360, with the dB of that frame. It is lower than in the
table: the same things have nine times fewer pixels there.

**Detail:** fine textures, and a floor with thin stripes.
![Detail: noisy, Cleanly, reference](../images/compare_detail.png)

**Fog:** volumetric light (shown 1.5 stops brighter).
![Fog: noisy, Cleanly, reference](../images/compare_fog.png)

**Interior:** caustics through glass, soft shadows.
![Interior: noisy, Cleanly, reference](../images/compare_interior.png)

## Camera footage

**Footage:** a dark training simulator, lit by its screens (shown 2 stops brighter), and a young eagle with its wings
open (shown 1 stop brighter).
![Camera footage: as shot, and cleaned by Cleanly](../images/compare_camera.png)

There is no score here: footage has no clean version to compare it with.

Camera footage: NASA, images.nasa.gov
