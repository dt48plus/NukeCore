# Results

[Home](README.md) · [Quick start](Quick-start.md) · [Inputs and layers](Inputs.md) · [Settings](Settings.md) · **Results** · [Limits](Limits.md) · [Cleanly](../README.md)

---

## CG renders

Four CG scenes, 640×360, 8 frames each, rendered at 32 samples and compared with the same frames at 4096 samples.
PSNR in dB on the tonemapped image, average of the 8 frames. It says how close a picture is to the reference: higher
is better. All settings are at their defaults, so **refine** is on *2x*.

| What is plugged in | Detail | Depth of field | Fog | Interior | **Average** |
|---|---|---|---|---|---|
| Noisy input (32 samples) | 42.82 | 41.06 | 39.89 | 29.77 | 38.39 |
| Core, beauty only | 51.19 | 51.22 | 54.81 | 43.12 | 50.09 |
| Core, albedo + normals | 53.10 | 52.46 | 54.81 | 43.74 | 51.03 |
| Core, albedo + normals + motion vectors | 54.11 | 52.66 | 54.81 | 43.61 | **51.30** |
| Spectral, beauty only | 50.70 | 49.98 | 52.91 | 41.81 | 48.85 |

- Albedo and normals add 0.9 dB on average. Render them if you can.
- Motion vectors add 0.3 dB on average: +1.0 on Detail, +0.2 on Depth of field,
  0 on Fog and -0.1 on Interior.
- On a render, use Core even when the beauty is all you have. Spectral is there for footage.

The dB written on the three pictures below is that of the frame shown. The table gives the average of the 8 frames.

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
